to my surprise, doing one convolution with the difference of kernels, seems to be equivalent to the difference of two convolutions:

<table><tr><td>

```
Mat g1 = getGaussianKernel(3, CV_PI*1);
Mat g2 = getGaussianKernel(3, CV_PI*.5);
cerr << g1.t() << g1.size() <<  endl;
cerr << g2.t() << endl;

//ocv.convertTo(ocv,CV_32F);

Mat f1,f2,f3,f4,r;

filter2D(ocv,f1,CV_32F,g1);
r.push_back(f1);

filter2D(ocv,f2,CV_32F,g2);
r.push_back(f2);

filter2D(ocv,f3,CV_32F,g1-g2);
f3 *= 200;
r.push_back(f3);
f4 = (f1-f2)*200;
r.push_back(f4);

ocv = r;
cerr << sum(f4-f3) << endl;
cerr << f3(Rect(20,20,5,5)) << endl;
cerr << f4(Rect(20,20,5,5)) << endl;

```

</td>
<td>
![](https://github.com/berak/uniform-lbp/raw/master/img/dog.png)
</td></tr>
