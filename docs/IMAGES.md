# Image sources

| Site use | Source | Web treatment and credit |
| --- | --- | --- |
| Homepage profile | `image-97964a4a.jpg`, the supplied headshot in a navy blazer. The original handoff describes this asset as `Professional headshot in a navy blazer.png`. | `assets/david-eskoundos.webp`, resized to 640 × 640 from the supplied square image and compressed without cropping. Alt text identifies David. No photographer is named in the supplied material. |
| Homepage marine project and marine case study | `David_ESKOUNDOS_Master_Thesis_Report-FINAL.pdf`, §8.4.3, Fig. 8.9, printed p. 78 (viewer p. 95). The same image is used in both places and leads the marine case study immediately after the project introduction. | `assets/pool-square-test.webp`, the figure's photo extracted and resized to 1120 × 505 without cropping or retouching. The on-site caption credits David Eskoundos's thesis and identifies the stationary-USV run with active winch control. The figure has no separate photographer or third-party credit in the supplied thesis; the caption does not claim who took it. |
| Marine case study, What I Worked On | `David_ESKOUNDOS_Master_Thesis_Report-FINAL.pdf`, §5.6, Fig. 5.5, printed p. 36 (viewer p. 53). | `assets/hmi-winch-tab.webp` is the full 1850 × 1055 screenshot extracted from the thesis and encoded as lossless WebP. The case study shows four separate lossless crops from that exact screenshot: the measurements, the speed-command heading, the enable checkbox, and the command row. The gaps between the crops make clear where blank panel space was omitted. The caption credits the exact figure and printed page and links to the full image. The full thesis remains outside the site. |

## Images reviewed but not used

- The thesis's Fig. 8.6 (printed p. 75) shows the pool setup. Fig. 8.9 was chosen because it clearly shows both vehicles during the square-path comparison described on the page.
- Fig. 5.4 (printed p. 34, viewer p. 51) shows the ROV camera and control settings in active and basic views. Fig. 5.5 was a closer fit for the case study because it shows the tether measurements and speed controls in a single tab.
- `Poster_Symposium___NTNU (5).pdf`, p. 1: Fig. 1 is a composite system overview, and Figs. 2 and 3 are architecture diagrams. These are less direct evidence of the pool test than Fig. 8.9.
- The thesis credits Fig. 6.1 as adapted from Ornella Tortorici's thesis. It was not used. No third-party figure or stock imagery was added. This source list is not a statement of general reuse rights.
- Published cantilever benchmark: [ICINCO paper](https://www.scitepress.org/Papers/2026/152211/152211.pdf), Fig. 2, printed p. 424 (PDF p. 3), by David Eskoundos, Anatol Pashkevich, Kevin Subrin, and Stéphane Caro. This review commit links to the figure in the paper. The publisher declares [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/); republication for this portfolio was not established. The official LS2N and ANR RAPHy records did not supply an alternative project image with confirmed reuse terms.


## Architecture diagram (earlier release)

The marine case study cites David Eskoundos's master's thesis, Fig. 7.1, printed p. 50 (PDF p. 67). The earlier release did not host the original. The follow-up below uses the author-approved thesis figure without linking the private repository.

## BlueROV2 project figures

- [*Final Report - CIRTESU*](https://github.com/david-eskoundos/Autonomous-Search-And-Recovery-SAR-of-Underwater-Objects-using-BlueROV2/blob/b8f9f1dd5e06f617ab5ef0a8b45e6910e1d852e8/Bluerov_Cirtesu_Report.pdf), by David Eskoundos and Shubh Singhal: Figure 4 (PDF p. 2) shows the assembled gripper design; Figure 9 (PDF p. 4) shows a camera frame with YOLOv5 detections of the target box and handle.
- Figure 9 was reviewed for the earlier release because it illustrates the perception system. Figure 4 is a narrow design rendering, not an in-pool photo. No separate image rights notice was found in the report and the public repository does not declare a license. The site links to the report rather than rehosting either report figure. The follow-up uses a separate approved presentation still.

## Project media follow-up

| Published media | Source and web treatment |
| --- | --- |
| Complete marine system | David Eskoundos's master's thesis, Fig. 4.1, printed p. 18 (PDF p. 35). The full-size link preserves the extracted figure at 1280 × 720 as a WebP. Local lab network addresses are covered on both the preview and full-size derivative. |
| ROS 2 diagram | Same thesis, Fig. 7.1, printed p. 50 (PDF p. 67). The superseding release serves the extracted 5476 × 4856 illustration as a local PNG, with responsive WebP previews. The private code repository and the full thesis are not redistributed. |
| Eureka | `Formal and Professional Portfolio by Slidesgo.pptx`, slide 5: original screen recording. The video poster uses a frame at 0:03 from the published clip, cropped to the simulation viewport rather than the surrounding black player area. The site credits the related upstream Eureka research without rehosting its overview graphic. |
| Hand-Mimicking Robot | `Formal and Professional Portfolio by Slidesgo.pptx`, slide 8: prototype photo; slide 9: both original embedded clips. |
| 4-DOF Humanoid Arm | `Formal and Professional Portfolio by Slidesgo.pptx`, slide 15: prototype photograph and CAD view; slide 16: project poster with team and GUC credit. The poster is not published. |
| BlueROV2 Visual Servoing | `Formal and Professional Portfolio by Slidesgo.pptx`, slides 11–13, and `Personal Presentation.pptx`, slides 6–7, contain the same three unique clips. Slide 7 of `Personal Presentation.pptx` supplies the underwater still. The site publishes each clip once and masks/crops incidental people where applicable. This is not the search-and-recovery project. |
| Multi-UAV planning | `Formal and Professional Portfolio by Slidesgo.pptx`, slide 18: original path plot. Project credits are in the [team repository](https://github.com/HadiElnemr/UAVs-Task-Assignment-and-Path-Planning). |
| BlueROV2 Search and Recovery | `Personal Presentation.pptx`, slide 10: original underwater detection still and gripper CAD render. Credits: David Eskoundos and Shubh Singhal, CIRTESU, Universitat Jaume I. The slide's external videos are not republished. |

The six embedded project clips were converted to H.264 MP4 with browser playback controls, lazy media loading, poster images, and descriptive captions. The web copies omit audio. Neither raw deck, the thesis PDF, its original private repository, the unapproved NTNU poster or thesis videos, private preview files, nor unpublished Exechon/Kinematic model imagery is bundled here.

## Engineering case-study additions

| Site use | Source and web treatment |
| --- | --- |
| 4-DOF arm, coordinate frames | `image-d9bee5af.jpg`, the supplied team poster *Modeling and Control of a Humanoid Arm for Assisting Humans with Tremor*, Fig. 4; also shown on `Formal and Professional Portfolio by Slidesgo.pptx`, slide 16. Only the coordinate-frame graphic is cropped to `assets/projects/humanoid-arm-kinematic-frames.webp`. The full poster, student numbers and QR code are not published. |
| 4-DOF arm, simulation comparison | Same team poster, Fig. 6. The crop `assets/projects/humanoid-arm-simscape-comparison.webp` shows derived-model and Simscape outputs, not an instrumented hardware trial. [Hadi Elnemr’s case study](https://hadielnemr.github.io/projects/4_dof_robot_arm/) hosts the simulation animation and exhibition photos; the portfolio links there without copying them. The existing prototype and gripper CAD images from slide 15 remain. The prototype uses the same original photo from `image-6752b005.jpg`, cropped to remove its baked-in report caption and margins. |
| Multi-UAV benchmark 1 | Four plots regenerated from the [team repository at commit `2312c8fa9e89aa887bae0913d870ce6c82657abf`](https://github.com/HadiElnemr/UAVs-Task-Assignment-and-Path-Planning/commit/2312c8fa9e89aa887bae0913d870ce6c82657abf), benchmark 1 (`small`: 5 UAVs, 5 targets, 10 × 10), random seed `42` reset independently for each run. Used the original pipeline entry points for SA, GA, ACO–WOA and ACO–DA (with ant-colony assignment enabled), and their Matplotlib `path_planning_paths.png` outputs. Each was resized from 1200 × 1200 PNG to 1000 × 1000 WebP without cropping. The original portfolio plot (slide 18) remains as a historical project visual; its scenario and method are not assigned to it. |

## Doctoral research: published Tripteor X7 reference images

Source: Hélène Chanal, Aurélie Guichard, Benoît Blaysat, and Stéphane Caro, [Elasto-Dynamic Modeling of an Over-Constrained Parallel Kinematic Machine Using a Beam Model](https://doi.org/10.3390/machines10030200), *Machines* 2022, 10(3), 200. © 2022 by the authors, licensee MDPI. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The publisher article's captions do not specify a separate source or license for these figures.

- Figure 1, p. 2: the left-hand photograph only, cropped out of the published two-panel figure and encoded as WebP. The homepage uses a resized copy.
- Figure 9, p. 14: complete published CAD and cross-section graphic, resized and encoded as WebP. It appears only on Doctoral Research.
