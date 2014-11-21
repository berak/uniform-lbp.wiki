an overview of preprocessing methods:
<table><tr><td>

<img src=http://i.stack.imgur.com/caYm2.jpg?s=128>

<br>

<img src=http://i.imgur.com/B7iqJDk.png>

</td><td>
<code><pre>




//--------------------------------


Mat ocv; // our color input image





//--------------------------------


Mat gray; 
cvtColor(ocv,gray,COLOR_BGR2GRAY);


//--------------------------------

Mat eq;
equalizeHist(gray,eq);

//--------------------------------

Mat cl;
Ptr<CLAHE> clahe(createCLAHE(70));
clahe->apply(gray,cl);
res.push_back(cl);


//--------------------------------

Mat re;
Ptr<bioinspired::Retina> retina(bioinspired::createRetina(gray.size()));

// (realistic setup)
bioinspired::Retina::RetinaParameters ret_params;
ret_params.OPLandIplParvo.horizontalCellsGain = 0.9;
ret_params.OPLandIplParvo.photoreceptorsLocalAdaptationSensitivity = 0.39;
ret_params.OPLandIplParvo.ganglionCellsSensitivity = 0.39;
retina->setup(ret_params);

retina->run(gray); 
retina->getParvo(re);
res.push_back(re);

</code></pre>
</td></tr></table>
