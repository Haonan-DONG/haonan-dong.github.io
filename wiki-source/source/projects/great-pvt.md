# GNSS positioning with GREAT PVT

## Goal and current progress

I am adding GNSS precise positioning to my multisensor fusion learning, alongside OpenVINS and FAST-LIVO2. I chose [GREAT-PVT](https://github.com/GREAT-WHU/GREAT-PVT), developed by the Wuhan University GREAT group, to study PPP observation models and estimation through a working example.

On 9 December 2026, I completed the source build, extracted the supplied PPP sample and inspected its configuration. The first PPP processing run is still pending. No positioning accuracy or convergence result has been measured yet.

## Build from source

GREAT-PVT is a standalone C++ application; it does not need to be built in a ROS2 workspace. The repository used in this session is at `~/code/GREAT-PVT` on Ubuntu. The exact source commit has not yet been recorded.

From the repository root, the build commands were:

```bash
cmake -S src -B src/build -DCMAKE_BUILD_TYPE=Release
cmake --build src/build --config Release -j2
```

The build completed successfully. The next session should record `git rev-parse HEAD` and the generated executable location before running the sample.

## Locate the matching sample configuration

The supplied archive is `sample_data/PPPFLT_2023305.zip`. Extraction into an identically named directory produced a nested folder:

```text
sample_data/
  PPPFLT_2023305/
    PPPFLT_2023305/
      xml/
      obs/
      gnss/
      model/
      upd/
      result/
```

The initial `find` command used `-maxdepth 2` and showed no files because of this additional nesting. Searching without that depth limit located the XML configurations and supplied reference results.

The general template `doc/GREAT_PPP.xml` was configured for 9 February 2024 and different inputs. Instead of editing that template to fit a 2023 sample, I selected the configuration bundled with the sample:

```text
xml/GREAT_PPPFLT_static_DF_Float.xml
```

The sample also includes static and kinematic configurations, float and fixed solutions, and supplied `.flt` result files. These existing results are references, not outputs generated during this session.

## First experiment configuration

Start with static, dual-frequency, float PPP to reproduce a baseline before studying ambiguity fixing.

| Setting | Value inspected in the sample XML |
| --- | --- |
| Processing date | 1 November 2023, 00:00:00 to 23:59:30 |
| Sampling interval | 30 seconds |
| Stations | HARB and GODN |
| Constellations | GPS, Galileo, BDS and GLONASS |
| Observation combination | `RAW_ALL` |
| Number of frequencies | `2` |
| Kinematic mode | `pos_kin: false` |
| Ambiguity fixing | `fix_mode: NO` |
| Elevation cutoff | 7 degrees |
| Estimator selection | `FLT`, with filter method `srcf` |

The configuration enables phase observations and estimates tropospheric and ionospheric parameters. Its input paths include RINEX observations, broadcast navigation, precise satellite clocks and orbits, antenna corrections and other model files. The UPD input is commented out in this float configuration.

## Prepare Linux paths and separate outputs

The bundled configuration uses Windows-style backslashes. The next step is to make a local copy with forward slashes and direct output to `result_local`, preserving the supplied `result` directory and original XML.

The following preparation commands were provided at the end of the session; their execution and the existence of the generated file still need confirmation:

```bash
cd ~/code/GREAT-PVT/sample_data/PPPFLT_2023305/PPPFLT_2023305

python3 - <<'PY'
from pathlib import Path

src = Path('xml/GREAT_PPPFLT_static_DF_Float.xml')
text = src.read_text()
text = text.replace('\\', '/')
text = text.replace('./result/', './result_local/')

Path('result_local').mkdir(exist_ok=True)
Path('xml/static_float_linux.xml').write_text(text)
print('Created xml/static_float_linux.xml')
PY

find ~/code/GREAT-PVT -type f -name 'GREAT_PVT' -executable
```

Relative inputs such as `obs/harb3050.23o` are intended to resolve from the inner sample directory shown above. Keep that working directory when running the example, and verify that each configured input exists.

## Resume here

1. Confirm `xml/static_float_linux.xml` exists and its output paths point to `result_local`.
2. Locate the compiled `GREAT_PVT` executable and record the source commit.
3. From the inner sample directory, run the executable with `-x xml/static_float_linux.xml`, using its actual executable path.
4. Inspect the console output and newly generated `.flt` files before comparing them with the supplied reference results.

After reproducing the example, trace the pseudorange and carrier-phase residuals and the estimated receiver position, clock, atmospheric parameters and ambiguities. GNSS integration with the visual-LiDAR-inertial pipeline is a later task.

## References

- [GREAT-PVT source, build instructions and sample data](https://github.com/GREAT-WHU/GREAT-PVT)
- [GREAT-PVT documentation and configuration templates](https://github.com/GREAT-WHU/GREAT-PVT/tree/main/doc)
- [Supplied sample archives](https://github.com/GREAT-WHU/GREAT-PVT/tree/main/sample_data)
