## Updates since last meeting:

- The professor confirmed the rescope: same idea, but the main output is now a bounding box around the fracture.
- New plan:
  - Baseline: split each image into a 32x32 grid, extract SIFT/HOG features per patch, and predict fracture per patch with logistic regression and gradient boosting.
  - Small CNN from scratch that classifies the image and draws the box.
- Metrics: classification metrics plus IoU.
- Tasks: data pipeline (Fahim), baseline (Zahra), CNN (Lloyd).

## Roadblocks:

- Too few negatives (cast but no fracture). Plan: crop out the fracture and rotate or flip the rest.
- Some checkpoint items aren't done yet because the baseline changed.

## Items to look into:

- SIFT and HOG features.
- R-CNN / Faster R-CNN for boxes.
- Heatmaps for explainability.

## Side notes/questions to address:

- Checkpoint due Monday, Nov 23.
- Use the paths from snap.config.

## Action items for the future:

- Fahim: push the data pipeline notebook by Nov 20.
- Run with one seed first, add the other two seeds after, and save the models.
- Heatmaps or boxes on a few example images.
- All done by Sunday, Nov 22.