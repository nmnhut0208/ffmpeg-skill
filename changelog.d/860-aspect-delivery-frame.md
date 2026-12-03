### Fixed

- `fit.py --aspect` alone gives a deliverable frame (#860): a shape fitted inside the source whose short side is under 1080 is the usual delivery frame of that shape instead (9:16 from 1280x720 is 1080x1920, not 406x720; 16:9 1920x1080, 1:1 1080x1080, 4:5 1080x1350). The source's own shape keeps its size, and a larger source keeps the frame fitted inside it. render.py's fit stage and `--export-timeline`'s sequence frame use the same rule. A note says the frame written, whether it is smaller than or enlarged from the source, and that `--width`/`--height` set the size.
