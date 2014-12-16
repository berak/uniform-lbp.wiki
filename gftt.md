instead of processing SIFT or such on a regular grid, 

accumulate a mean image from cropped lfw:

        Mat data(90,90,CV_32F,Scalar(0));
        for (unsigned int i=0; i<curr.size(); ++i)
        {
            FR_lfwObj *example = static_cast<FR_lfwObj *>(curr[i].get());
            Mat img1 = imread(path+example->image1, IMREAD_GRAYSCALE);
            Mat img2 = imread(path+example->image2, IMREAD_GRAYSCALE);
            Mat roi1(img1,Rect(80,80,90,90));
            Mat roi2(img2,Rect(80,80,90,90));

            accumulate(roi1,data);
            accumulate(roi2,data);
        }
        data /= (curr.size() * 2);
        data.convertTo(meanI, CV_8U);


![](https://github.com/berak/uniform-lbp/raw/master/img/lfw2mean.png)

then get GFTT keypoints:

    vector<KeyPoint> kp;
    Ptr<Feature2D> gftt = GFTTDetector::create(64);
    gftt->detect(meanI, kp);

![](https://github.com/berak/uniform-lbp/raw/master/img/lfw2kp.png)

or maybe, even KAZE:

    // lowered threshold to get enough keypoints
    Ptr<Feature2D> kaze = KAZE::create(true,true,0.00008); 

![](https://github.com/berak/uniform-lbp/raw/master/img/lfw2kp_kaze.png)

now use those, to get/compare descriptors, or place Rects around them for lbph. 

nice & fast !