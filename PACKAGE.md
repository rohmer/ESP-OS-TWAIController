# TWAIController: package usage

This repository preserves the current `ESPOS/components/Drivers/TWAI/TwaiController` source from
[ESP-OS](https://github.com/rohmer/ESP-OS.git), together with its listed
documentation, examples and test fixtures. `.espos-library.json` records their
original paths. Vendored source inventories, notices and licenses retain their
upstream ownership. This extraction does not grant a new license; consult the
existing license and notice files before redistributing any source.

## Dependencies

No peer ESP-OS library is declared. SDK and bundled third-party requirements remain in CMakeLists.txt.

The host contract suite additionally checks the borrowed `TwaiDriver` facade.
Its test-only peer closure includes `driver_twai` and its `driver_core`
dependency at the recorded immutable commits. These peers are restored by the
test runner and do not become production dependencies of `TwaiController`.

## ESP-IDF integration

Put this checkout in your project's `components/espos_driver_twai_controller` directory, or clone it
into a directory named `espos_driver_twai_controller` and add that path to `EXTRA_COMPONENT_DIRS`
before including ESP-IDF's project CMake. ESP-IDF uses the checkout directory's
basename as its component name, so retain this canonical name. Add `espos_driver_twai_controller`
to the consuming component's `REQUIRES` (public headers) or `PRIV_REQUIRES`
(implementation only). Put each peer component above in a directory named for
its listed ESP-IDF component, including when using `EXTRA_COMPONENT_DIRS`.
ESP-OS drivers export their original include spellings through `include/`.
The original ESP-OS `Drivers` aggregate may also compile the same sources;
choose one integration method to avoid compiling a driver twice.
Preserved examples retain their original ESP-OS relative paths. Run those
projects in an ESP-OS checkout with this package installed at its recorded
source path; their CMake project directories are integration examples rather
than direct standalone build entry points.

This driver builds against ESP-IDF; host tests compile the real implementation against their SDK contract fixtures.

## Tests

```sh
python tools/test_library.py --list
python tools/test_library.py --espos-root /path/to/ESP-OS
```

The runner creates an isolated ESP-OS-shaped workspace and restores the original
fixture paths before running CMake, building, and invoking CTest. An explicit
ESP-OS checkout supplies integration assets and peers. It accepts either the
outer repository or its inner `ESPOS` directory, and does not edit that checkout.
Use `--suite` to select one listed suite and `--configure-only` to inspect CMake
configuration without building. `--fetch-dependencies` can instead fetch the
declared peer closure at recorded full commit pins; suites needing other ESP-OS
integration assets still require `--espos-root`. Fetching is opt in.

Included native suite paths:

- `tests/native_external/twai` (original `ESPOS/components/Drivers/tests/twai`)
