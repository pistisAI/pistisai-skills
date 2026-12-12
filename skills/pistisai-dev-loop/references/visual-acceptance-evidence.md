# Visual acceptance evidence for the Flutter desktop app

A gate that says "closing requires `evidence:witnessed` — a witnessed run" is not a dead end. A green assertion plus a committed baseline image plus the captured artifact bundle is stronger evidence than a human squinting at a window, and it runs on every PR. This file is the verified way to get there, and the traps in the way.

## What does not work

- **`IntegrationTestWidgetsFlutterBinding.takeScreenshot`.** The Linux desktop embedder does not implement the `captureScreenshot` channel method; the call yields no usable bytes. The docs and the API page both imply it is general — it is not, for desktop. Anything built on it silently captures nothing, which is the failure mode this evidence exists to prevent.
- **Screen grabs as the primary signal.** A composited grab omits Wayland-native windows, and `scrot` under Xwayland returns a black frame. Both look like "the app is broken" and mean nothing.

## What works

**1. Device goldens — real screenshots of the running app.**

`package:integration_test` ships `VmServiceProxyGoldenFileComparator.useIfRunningOnDevice()`. Called in the test's `main()`, it replaces the golden comparator with one that proxies the comparison over the **VM service** to a driver process on the host, so `matchesGoldenFile` works on desktop with no embedder screenshot support at all. Pair it with the extended driver, which receives the bytes and writes them out:

```dart
// test_driver/integration_test_driver_extended.dart
import 'dart:io';
import 'package:integration_test/integration_test_driver_extended.dart';

Future<void> main() => integrationDriver(
      onScreenshot: (String name, List<int> bytes, [Map<String, Object?>? args]) async {
        final file = File('integration_test/goldens/actual/$name.png');
        await file.create(recursive: true);
        await file.writeAsBytes(bytes);
        return true;
      },
    );
```

```dart
// integration_test/visual/<screen>_visual_test.dart, in main()
VmServiceProxyGoldenFileComparator.useIfRunningOnDevice();
```

Run it under a virtual display:

```bash
xvfb-run -a flutter drive \
  --driver=test_driver/integration_test_driver_extended.dart \
  --target=integration_test/visual/<screen>_visual_test.dart -d linux
```

Read `package:integration_test/lib/src/integration_test_driver_extended.dart` in the installed SDK for the exact `onScreenshot` signature before writing it — it has changed shape between releases.

**2. Widget goldens — the cheap per-PR guard.**

`flutter test` + `matchesGoldenFile` needs no display and runs headless in CI in seconds. This is the layer to put on every PR; the device layer is for the release gate and for the screens that depend on real window chrome.

**3. The diff is the artifact.**

On failure Flutter writes the actual image and a masked diff beside the expected one. Upload the golden directory and `failures/` with `if: always()`, so a red run leaves something a human can look at instead of a log line to read.

## Designing the gate

- Replace `evidence:witnessed` with `evidence:ci-visual`: green assertion + committed baseline + artifact bundle naming the commit. A human only intervenes when a diff appears — a review of a change, not a manual rehearsal of the journey.
- One visual test per journey, with **named** snapshots at the checkpoints that matter, not one screenshot of the final state. The name is the evidence (`j2_answer_with_citation.png`).
- Keep the assertion mechanical: the citation resolves to a real file and page, the record exists in the CSV, the banner is absent. The screenshot corroborates; it does not decide.

## Pitfalls

- **Pumping the widget in isolation hides the bug.** A screen rendered without window chrome, at a pinned `devicePixelRatio` of 1.0, passes while the shipped window overflows. Pin the logical size the real window actually yields — the outer window size minus its chrome, not the outer size — and assert no overflow exception, not merely that the buttons are hit-testable. That is how a wizard that overflows on first launch passes a size matrix that claims to cover that size.
- **Golden flake across machines** comes from fonts and platform rasterisation, not from the layout. Bundle the font in the test tree and pin the runner image, or use a tolerant comparator (pixel/SSIM with ignore regions). Do not "fix" flake by loosening the assertion — that hands back the silence the test was bought to remove.
- **The device leg hangs without an explicit device.** `flutter test integration_test/...` on a headless runner waits forever for a device that never appears and dies at the job timeout (45 minutes of nothing, then "failed"). Give it `-d linux` after a Linux build, under `xvfb-run`, and run the whole leg under a hard local timeout when you test it. Keep the headless widget golden as the **required** gate and the device leg in its own workflow: if it must be `continue-on-error: true` while it stabilises, open an issue to make it blocking — a non-blocking visual check catches nothing, and silence is what this file exists to remove.
- **A visual test that cannot fail is worthless.** Break the layout deliberately, show the diff and the failing line, revert, show it green again, and put both outputs in the PR body.
- **A test file with no assertions passes.** Before accepting "N tests green", count them: `grep -cE "^\s*test\(" <file>` against `grep -c "expect(" <file>`. Tests with zero assertions are decoration, and a `print('Skipping test: …')` inside a `test()` body is a false claim of coverage that CI reports as passing.
