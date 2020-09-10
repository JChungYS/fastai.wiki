Sep 10, 2020

Good morning! Around 8:50a.m. HK time.
I tried to run the cat image recognizer again. This time using Collab, rather than Gadient.

Here is:

```
epoch	train_loss	valid_loss	error_rate	time
0	0.183568	0.028306	0.008796	00:51
0	0.062427	0.025499	0.007442	00:56
```
Compare with training done before with Gradient about one week ago.

Comapring loss and Error with resnet34,50 and 101:
```
epoch	train_loss	valid_loss	error_rate	time
with resnet34
0	0.174371	0.021575	0.005413	00:47
0	0.060978	0.011289	0.006766	00:52
With resnet50
0	0.094480	0.017229	0.004736	00:56
0	0.051758	0.015762	0.004060	01:13
with resnet101
0	0.084284	0.012888	0.003383	01:25
0	0.052609	0.013262	0.002706	02:00
```


Questions:

1. Why the rate is higher in today's experiment?


Why there are two lines in the previous session
