# Meeting logs 11-15-2026:

## Updates since last meeting:
- Reviewed standard procedures for workflow
  - Naming conventions for notebooks
  - Descriptive commit messages
  - Pushing to feature branch and creating pull request before merging to main
- Reviewed the findings on both the full and clean test set
  - Frozen ImageNet ResNet-50 with Logistic Regression reached AUC 0.918 on full test set, and 0.861 on clean test set
  - Gradient Boosting reached 0.918 on full test set and 0.863 on clean test set
- Discussed edits to make to notebooks such as:
  - Adding cross-validation
  - Adding checkpoints to save the model regularly
  - Model confidence score

## Roadblocks:
- No specific roadblocks discussed so far.

## Items to look into:
- Detaching from Google Colab to ensure reproducibility

## Side notes/questions to address:
- Discussed additional meeting times:
  - briefly after class

## Action items for the future:
- Explore explainability on the baseline models
- Train a CNN from scratch
- Test the baseline data on new data