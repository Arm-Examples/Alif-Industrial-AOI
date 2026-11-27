# Alif Industrial Automated Optical Inspection (AOI)

**On-device visual quality inspection on the Alif Ensemble E8**

This project demonstrates an industrial automated optical inspection workflow
running entirely on the edge. An OV5675 camera captures an image, a quantized
MobileNetV2 model runs through ExecuTorch on the Arm Ethos-U85 NPU, and the
Alif Ensemble E8 AppKit reports a simulated PASS or FAIL result on its display
and LEDs.

> [!IMPORTANT]
> This is a hackathon demonstration, not a production inspection system. The
> conveyor is simulated by moving objects or images in front of the camera,
> and animal recognition is used as a proxy for acceptable parts. The project
> has no motor, PLC, reject actuator, emergency-stop control, defect-trained
> model, or measured industrial accuracy.

## Demo workflow

The application starts in STOP mode and provides three touchscreen controls:

| Control | On-board behavior | Simulated AOI behavior |
| --- | --- | --- |
| **SINGLE** | Classifies one frame and retains the result | Stop-and-inspect station |
| **LIVE** | Repeatedly classifies incoming frames | Continuous conveyor inspection |
| **STOP** | Stops new inference and clears the result LEDs | Paused inspection; not a safety stop |

The current UI displays **YES** or **NO**:

| Display | Simulated result | Indicator |
| --- | --- | --- |
| **YES** | GOOD / PASS | Green LED |
| **NO** | REJECT / FAIL | Red LED |

The physical joystick remains available as a backup SINGLE trigger. An
inference already in progress is not cancelled when STOP is selected.

## How it works

```mermaid
flowchart LR
    Camera[OV5675 camera + ISP] --> Frame[224 x 224 RGB frame]
    Frame --> Preview[LCD preview]
    Frame --> Normalize[ImageNet normalization]
    Normalize --> Model[MobileNetV2 via ExecuTorch]
    Model --> NPU[Ethos-U85 NPU]
    NPU --> Top3[Top-three ImageNet classes]
    Top3 --> Rule[Animal allowlist rule]
    Rule --> Result[YES / NO display and LEDs]
    Touch[SINGLE / LIVE / STOP] --> Model
```

The network retains its original 1,000 ImageNet outputs. Firmware selects the
top three classes and returns YES when any class is in the explicit animal or
stuffed-animal allowlist (zero-based ImageNet IDs `0..397` and `850` for teddy
bear). This is application postprocessing, not a retrained binary classifier or
a calibrated confidence threshold.

## Hardware and software

| Component | Role |
| --- | --- |
| Alif Ensemble E8 AI/ML AppKit, Cortex-M55 HP | Application platform |
| OV5675 camera and ISP | Captures 224 x 224 RGB model input |
| Arm Ethos-U85, 256-MAC configuration | Accelerates model inference |
| ExecuTorch | Embedded model runtime |
| GT911 touchscreen, LVGL, and LCD | Preview and inspection controls |
| AppKit LEDs | PASS / FAIL indication |

Touch and camera share an I2C peripheral. The application overlay serializes
access through the existing camera transport. The LCD enlarges and center-crops
the preview for the 480 x 800 panel; the model still receives the original
224 x 224 image.

## Model

The included model is based on TorchVision MobileNetV2 with ImageNet-1K V2
weights. It was calibrated with 60 natural photographs and exported with
per-channel INT8 weights, per-tensor INT8 activations, the `ethos-u85-256`
target, and the `Shared_Sram` memory configuration. The neural network was not
fine-tuned.

| Property | Value |
| --- | --- |
| File | `mv2_cal60_imagenet_v2_ethos-u85-256_shared_sram.pte` |
| Size | 3,470,320 bytes |
| SHA-256 | `f468ea2feae405abd7cfb9c0e95a7e9a357fd42698646846dba5ec081411ec7a` |

Four recorded sample images produced matching FP32, PT2E INT8, and TOSA INT8
top-one predictions; three matched the expected top-one label. This is a smoke
test, not an ImageNet benchmark or proof of compiled-NPU numerical parity. See
[the model results](alif-industrial-aoi/model/RESULTS.md) for the evidence and
its limitations.

## Try the demo

1. Boot the firmware and confirm that the camera preview and touch controls
   appear. UART4 at 115200 baud can provide optional diagnostics.
2. Present a teddy bear or a dog/cat image and select **SINGLE**. A YES/green
   response occurs if an eligible animal class appears in the top three.
3. Present a non-animal object such as a muffin or electric fan and select
   **SINGLE**. A NO/red response occurs if the top three contain no eligible
   class.
4. Select **LIVE** and move the demonstration objects through the camera view
   to simulate a continuous inspection line.
5. Select **STOP** to pause new classifications while retaining the preview.

Predictions depend on framing, lighting, and the object. These examples
illustrate the interaction rather than guarantee a particular result.

## Build and deploy

The AOI application is distributed as an overlay for the
[Alif ML Embedded Evaluation Kit](https://github.com/alifsemi/alif_ml-embedded-evaluation-kit)
(MLEK), pinned to revision `d7c39929fe482c1ce17b7be03edfab1db03acf06`.
It does **not** build from the inherited Pico Faces CMSIS solution at this
repository's root.

Start with the documentation in the project package:

1. Follow [BUILD.md](alif-industrial-aoi/BUILD.md) to obtain the pinned MLEK
   dependencies, apply the overlay, build with the included model, and deploy
   with Alif SETOOLS.
2. Verify the included PTE before building:

   ```sh
   shasum -a 256 alif-industrial-aoi/model/mv2_cal60_imagenet_v2_ethos-u85-256_shared_sram.pte
   ```

3. Review [REPRODUCIBILITY.md](alif-industrial-aoi/REPRODUCIBILITY.md) for the
   clean-build attempt and remaining validation work.

### Reproduction status

The exact calibrated PTE and the complete application overlay are included.
The project author reports deploying the original working firmware with this
model. A later clean-checkout attempt did not reach compilation because
third-party dependency downloads failed, so a clean firmware rebuild has not
yet been demonstrated. No newly built firmware or additional hardware test is
claimed by this repository package.

The original 60 calibration images are not distributed. They are unnecessary
when building with the included PTE, but they are required to reproduce the
model export. Regenerated PTE files may not be byte-for-byte identical and must
be validated independently.

## Repository layout

The project-specific material is under `alif-industrial-aoi/`:

| Path | Contents |
| --- | --- |
| `overlay/` | Adapted classifier, touchscreen/UI, LED, and model-export sources |
| `patches/` | Supporting platform and LVGL changes |
| `scripts/prepare.py` | Validates and applies the overlay to a clean MLEK checkout |
| `config/appkit-e8.cmake` | AppKit E8 build settings and model hash check |
| `model/` | Included PTE, provenance manifest, and validation results |
| `deployment/` | SETOOLS image configuration template |
| `dependencies.lock.json` | Pinned source and submodule revisions |
| `source-manifest.json` | Submitted-source provenance |
| `SHA256SUMS` | Package integrity checksums |

The root-level CMSIS project files are inherited from the repository used
during development and belong to a separate Pico Faces example. They are not
the build entry point for this AOI application.

## Limitations and next steps

- The animal allowlist is a demonstration proxy, not a defect detector. False
  GOOD and false REJECT decisions are possible.
- The project does not measure or claim industrial inspection accuracy.
- Touch input, preview, and repeated inference share embedded processing time;
  STOP does not preempt an active inference.
- There is no conveyor control, object tracking, localization, encoder
  synchronization, or production safety integration.
- A production-oriented version should use task-specific inspection data and a
  validated detector or anomaly model, then integrate external control and
  safety systems appropriate to the inspection cell.

## Documentation and licensing

- [Detailed project notes](alif-industrial-aoi/README.md)
- [Build and deployment guide](alif-industrial-aoi/BUILD.md)
- [Reproducibility status](alif-industrial-aoi/REPRODUCIBILITY.md)
- [Model results](alif-industrial-aoi/model/RESULTS.md)

The repository contains components under multiple licenses. Preserve the
notices under [`alif-industrial-aoi/licenses/`](alif-industrial-aoi/licenses/)
and review the model-licensing notes in
[BUILD.md](alif-industrial-aoi/BUILD.md#model-licensing-status) before
redistributing the included PTE.
