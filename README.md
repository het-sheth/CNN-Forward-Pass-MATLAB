# CIFAR-10 classification in MATLAB

How often does the correct class make the top three guesses? This project implements the forward pass of a pretrained 18-layer convolutional network in MATLAB. It takes a 32 × 32 RGB image and returns a probability for each of ten classes.

## Reported results

The original evaluation used 10,000 CIFAR-10 test images.

| Metric | Accuracy | What counts as correct |
| --- | ---: | --- |
| Top 1 | 43.71% | The highest-ranked class matches the label. |
| Top 3 | Over 70% | The label appears among the three highest-ranked classes. |

The repository omits the model and data files needed to reproduce these figures.

## Run the demo

1. Place `CNNparameters.mat`, `cifar10testdata.mat` and `debuggingTest.mat` in the repository root.
2. Open that folder in MATLAB and run [main_demo_routine.m](main_demo_routine.m) from the Command Window.

```matlab
main_demo_routine
```

The demo shows how one image changes through convolution, ReLU, pooling and the fully connected layer before displaying the classification.

## Evaluate the model

Both evaluation scripts need the parameters and CIFAR-10 test data. Run them separately from the same folder.

| MATLAB command | Output |
| --- | --- |
| [`run_performance_evaluation`](run_performance_evaluation.m) | Top-1 accuracy and a confusion matrix with true classes in rows and predictions in columns |
| [`run_top_k_evaluation`](run_top_k_evaluation.m) | Accuracy as the number of guesses increases from 1 to 10 |

## Trace a prediction

[run_cnn_forward_pass.m](run_cnn_forward_pass.m) starts with [image normalization](apply_imnormalize.m), then applies repeated blocks of [convolution](apply_convolve.m), [ReLU](apply_relu.m) and [max pooling](apply_maxpool.m). A [fully connected layer](apply_fullconnect.m) produces class scores, which [softmax](apply_softmax.m) converts to probabilities.
