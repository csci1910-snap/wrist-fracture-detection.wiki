# Meeting logs 12-7-2026:

## Updates since last meeting:

- Reviewed the work completed since the previous meeting and discussed the remaining tasks.
- Reviewed the newly uploaded ViT notebook, which uses a different architecture while performing the same task as the other models.
- Discussed the results from the ViT notebook.
- Reviewed the results from the comparison notebook, which compares the performance of all the models.
- Discussed the results from the shift_eval notebook, focusing on how the models performed on external datasets:
  - FracAtlas showed low recall across most models, except for frozen VGG.
  - Localization performance on FracAtlas was very low, with results below 5%.
  - Some models performed better on the China dataset because many of the images were similar to those in the original GRAZ dataset.
- Discussed possible improvements to the shift_eval notebook.

## Roadblocks:

- The models showed low recall and poor localization performance on some external datasets.
- Discussed possible memorization issues affecting performance on the distribution-shift tests.
- Model files are too large to upload directly to GitHub.
- Reproducibility testing may be difficult due to the long training times:
  - VGG models took approximately 19 hours of GPU training time.
  - ViT models took approximately 10 hours of GPU training time.
  - Running the models on local computers, especially CPUs, would take significantly longer.

## Items to look into:

- Review and improve the responsible AI and error analysis document:
  - Include the missing ViT baseline test results.
  - Add the regularized ViT results to the comparison table, including both versions.
  - Make the cast and no-cast results clear in the GRAZ test section.
  - Clarify what the percentages in the interpretability analysis represent and how much performance increased or decreased.
  - Include test-set scores as reference points for comparing results on FracAtlas and other external datasets.
- Explore ways to make the model comparisons easier to understand.
- Look into how reproducibility testing can be handled given the long model training times.

## Side notes/questions to address:

- Discussed the importance of using the original GRAZ test results as reference points when evaluating external datasets.
- Discussed improvements needed in the shift_eval notebook and the responsible AI and error analysis document.
- Reviewed the remaining work and divided responsibilities among team members.

## Action items for the future:

- Complete the final project report.
- Update the scripts and README file.
- Document AI usage, including where and how AI tools were used during the project.
- Prepare the final presentation.
- Improve and reupload the notebooks and files discussed during the meeting.
- Finalize the responsible AI and error analysis document with clearer comparisons and missing results.
- Review the reproducibility requirements and determine how to address the long training times.