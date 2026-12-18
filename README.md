<h2>TensorFlow-FlexUNet-Image-Segmentation-Rice-Leaf-Disease (2026/12/18)</h2>

This is the first experiment of Image Segmentation for <b>Rice Leaf Disease</b>
 based on
our <a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model">TensorFlowFlexUNet Model</a>
 (<b>TensorFlow Flexible UNet Image Segmentation Model for Multiclass</b>) and a PNG 
 <a href="https://drive.google.com/file/d/1c33CkFJLfi-QyyDaJMcGdTv92KnMDWa-/view?usp=sharing">
Rice-Leaf-Disease-ImageMask-Dataset.zip</a> with colorized masks which 
was derived by us from the following Kaggle datasets:
<br><br>
<a href="https://www.kaggle.com/datasets/mdnomanhossain/riceleafimg">
<b>Rice Leaf Disease Image
</b>
</a> and 
<a href="https://www.kaggle.com/datasets/mdnomanhossain/riceleafseg">
<b>Rice Leaf Disease Segmentation
</b>
</a> by Md Noman Hossain.
<br><br>
<hr>
<b>Actual Image Segmentation for Rice Leaf Disease Images</b><br>
As shown below, the inferred masks predicted by our segmentation are somewhat similar to the ground truth masks,
 but differ in the details.<br>
<br>
<b>class_color_map={Bacterialblight: yellow,  Blast: green, Brownspot: red, Tungro: magenta}</b><br><br>
<table>
<tr>
<th>Input: image</th>
<th>Mask (ground_truth)</th>
<th>Prediction: inferred_mask</th>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/mini_test/images/BACTERAILBLIGHT3_080.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/mini_test/masks/BACTERAILBLIGHT3_080.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/mini_test_output/BACTERAILBLIGHT3_080.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/mini_test/images/BLAST2_037.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/mini_test/masks/BLAST2_037.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/mini_test_output/BLAST2_037.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/mini_test/images/brownspot_orig_097.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/mini_test/masks/brownspot_orig_097.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/mini_test_output/brownspot_orig_097.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/mini_test/images/TUNGRO3_113.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/mini_test/masks/TUNGRO3_113.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/mini_test_output/TUNGRO3_113.png" width="320" height="auto"></td>
</tr>
</table>
<hr>
<br>
<h3>1. Dataset Citation</h3>
The dataset used here was derived from <br><br>
<a href="https://www.kaggle.com/datasets/mdnomanhossain/riceleafimg">
<b>Rice Leaf Disease Image
</b>
</a> and 
<a href="https://www.kaggle.com/datasets/mdnomanhossain/riceleafseg">
<b>Rice Leaf Disease Segmentation
</b>
</a> by Md Noman Hossain.

<br><br>
The following explanation was taken from the websites above.
<br><br>
<b>About Dataset</b><br>
<b>Rice Leaf Disease Image
</b><br>
The Rice Leaf Disease Image Samples dataset is a foundational agricultural computer vision 
benchmark containing 5,932 RGB images of diseased rice leaves. Originally curated and published 
by Prabira Kumar Sethy et al. (2020) on Mendeley Data, this collection was developed to 
support automated plant pathology research, deep learning feature extraction, and early crop disease diagnosis.
<br><br>
Key Specifications & Composition
<br><br>
• Total Images: 5,932 color photographs in .jpg format.<br>
• Disease Classes: Distributed across four major rice leaf diseases:<br>
• Brown Spot: 1,600 images<br>
• Bacterial Blight: 1,584 images<br>
• Blast (Leaf Blast): 1,440 images<br>
• Tungro: 1,308 images<br>
• Data Acquisition: Collected directly from rice fields in western Odisha, India, using a Nikon DSLR-D5600 camera under natural field conditions, capturing varied lighting, backgrounds, and disease progression stages.
<br><br>
<b>Rice Leaf Disease Segmentation
</b><br>
RiceLeafSeg is a specialized semantic segmentation dataset providing expert-annotated, 
pixel-level ground-truth masks for the widely used collection of 5,932 diseased rice leaf images 
originally published by Sethy et al. (2020). Designed to advance automated plant pathology and 
agricultural computer vision, this dataset bridges the gap between image-level disease classification 
and precise lesion localization.
<br><br>
• Total Samples: 5,932 pixel-level segmentation masks corresponding one-to-one with the source RGB images.<br>
• Disease Classes: Covers four major rice leaf diseases across diverse stages and visual manifestations:<br>
• Brown Spot: 1,600 masks<br>
• Bacterial Blight: 1,584 masks<br>
• Leaf Blast: 1,440 masks<br>
• Tungro: 1,308 masks<br>
<br>
• Annotation Methodology: Each mask was manually delineated at the pixel level using Label Studio to accurately 
isolate diseased tissue regions from healthy leaf surfaces and backgrounds.<br>
• File Format: Delivered as .jpg mask files mapped by exact filename correspondence to the original dataset.<br>
<br>
<b>License</b><br>
Unknown
<br>
<h3>
2. Rice Leaf Disease ImageMask Dataset
</h3>
<h3>2.1 Download ImageMask Dataset</h3>
 If you would like to train this Rice-Leaf-Disease-Images Segmentation model,
 please download the dataset from Google Drive  
 <a href="https://drive.google.com/file/d/1c33CkFJLfi-QyyDaJMcGdTv92KnMDWa-/view?usp=sharing">
 Rice-Leaf-Disease-ImageMask-Dataset.zip</a>.
Expand the downloaded ImageMaskDataset and put it under <b>./dataset</b> folder to be
<br>
<pre>
./Rice-Leaf-Disease
├─Bacterialblight
│  ├─test
│  │  ├─images
│  │  └─masks
│  ├─train
│  │  ├─images
│  │  └─masks
│  └─valid
│      ├─images
│      └─masks
├─Blast
│  ├─test
│  │  ├─images
│  │  └─masks
│  ├─train
│  │  ├─images
│  │  └─masks
│  └─valid
│      ├─images
│      └─masks
├─Brownspot
│  ├─test
│  │  ├─images
│  │  └─masks
│  ├─train
│  │  ├─images
│  │  └─masks
│  └─valid
│      ├─images
│      └─masks
└─Tungro
    ├─test
    │  ├─images
    │  └─masks
    ├─train
    │  ├─images
    │  └─masks
    └─valid
        ├─images
        └─masks

</pre>
<br>
<b>Rice-Leaf-Disease Statistics</b><br>
<table>
<tr>
<td>
<img src ="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/Bacterialblight_Statistics.png" width="512" height="auto">
</td>
<td>
<img src ="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/Blast_Statistics.png" width="512" height="auto">
</td>
</tr>
<tr>
<td>
<img src ="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/Brownspot_Statistics.png" width="512" height="auto">
</td>
<td>
<img src ="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/Tungro_Statistics.png" width="512" height="auto">
</td>
</tr>
</table>
<br>
As shown above, the number of images of train and valid datasets is large enough to use for the
 training set of our segmentation model.
<br><br>
<h3>2.2 Train Sample Images and Masks</h3>
<h3>2.2.1 Bacterialblight</h3>
<b>Train_sample_images</b><br>
<img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/asset/B_train_images_sample.png" width="1024" height="auto">
<br>
<b>Train_sample_masks</b><br>
<img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/asset/B_train_masks_sample.png" width="1024" height="auto">
<br>
<h3>2.2.2 Blast</h3>
<b>Train_sample_images</b><br>
<img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/asset/Blast_train_images_sample.png" width="1024" height="auto">
<br>
<b>Train_sample_masks</b><br>
<img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/asset/Blast_train_masks_sample.png" width="1024" height="auto">
<br>
<h3>2.2.3 Brownspot</h3>
<b>Train_sample_images</b><br>
<img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/asset/Brownspot_train_images_sample.png" width="1024" height="auto">
<br>
<b>Train_sample_masks</b><br>
<img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/asset/Brownspot_train_masks_sample.png" width="1024" height="auto">
<br>
<h3>2.2.4 Tungro</h3>
<b>Train_sample_images</b><br>
<img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/asset/Tungro_train_images_sample.png" width="1024" height="auto">
<br>
<b>Train_sample_masks</b><br>
<img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/asset/Tungro_train_masks_sample.png" width="1024" height="auto">
<br>
<br>
<h3>
3 Train TensorFlowFlexUNet Model
</h3>
 We trained Rice-Leaf-Disease-Images TensorFlowFlexUNet Model by using the following
<a href="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/train_eval_infer.config"> <b>train_eval_infer.config</b></a> file. <br>
Please move to <b>./projects/TensorFlowFlexUNet/Rice-Leaf-Disease</b> folder and run the following bat file.<br>
<pre>
>1.train.bat
</pre>
This simply runs the following command.<br>
<pre>
>python ../../../src/TensorFlowFlexUNetTrainer.py ./train_eval_infer.config
</pre>
<hr>

<b>Model parameters</b><br>
Defined a small <b>base_filters=16 </b> and large <b>base_kernels=(11,11)</b> for the first Conv Layer of Encoder Block of 
<a href="./src/TensorFlowFlexUNet.py">TensorFlowFlexUNet.py</a> 
and a large <b>num_layers=8</b> (including a bridge between Encoder and Decoder Blocks).
<pre>
[model]
;You may specify your own UNet class derived from our TensorFlowFlexModel
model         = "TensorFlowFlexUNet"
generator     =  False
image_width    = 256
image_height   = 256
image_channels = 3
input_normalize = True
normalization  = False
num_classes    = 5
base_filters   = 16
base_kernels   = (9,9)
num_layers     = 8
dropout_rate   = 0.05
dilation       = (1,1)
</pre>
<b>Learning rate</b><br>
Defined a small learning rate.  
<pre>
[model]
learning_rate  = 0.00007
</pre>
<b>Loss and metrics functions</b><br>
Specified "categorical_crossentropy" and <a href="./src/dice_coef_multiclass.py">"dice_coef_multiclass"</a>.<br>
<pre>
[model]
loss           = "categorical_crossentropy"
metrics        = ["dice_coef_multiclass"]
</pre>
<b>Dataset class</b><br>
Specifed <a href="./src/ImageCategorizedMaskDataset.py">ImageCategorizedMaskDataset</a> class.<br>
<pre>
[dataset]
class_name    = "ImageCategorizedMaskDataset"
</pre>
<br>
<b>Learning rate reducer callback</b><br>
Enabled learing_rate_reducer callback, and a small reducer_patience.
<pre> 
[train]
learning_rate_reducer = True
reducer_factor     = 0.5
reducer_patience   = 4
</pre>
<b>Early stopping callback</b><br>
Enabled early stopping callback with the patience parameter.
<pre>
[train]
patience      = 10
</pre>
<b>RGB Color map</b><br>
Specified rgb color map dict for Rice-Leaf-Disease 2 classes.<br>
<pre>
[mask]
mask_datatype= "categorized"
mask_file_format = ".png"
;Rice-Leaf-Disease rgb color map dict for 1+4 classes.
;                   Bacterialblight: yellow,  Blast: green, Brownspot: red, Tungro: magenta   
rgb_map = {(0,0,0):0,(210, 210,20):1,(20, 210,20):2,(210, 20,20):3, (210, 20,210):4}

</pre>

<b>Epoch change inference callback</b><br>
Enabled <a href="./src/EpochChangeInferencer.py">epoch_change_infer callback</a></b>.<br>
<pre>
[train]
epoch_change_infer       = True
epoch_change_infer_dir   =  "./epoch_change_infer"
num_infer_images         = 6
</pre>

By using this callback, on every epoch_change, the inference procedure can be called
 for 6 images in the <b>mini_test</b> folder. This will help you confirm how the predicted mask changes 
 at each epoch during your training process.<br> 
<br>
<b>Epoch_change_inference output at starting (epoch 1,2,3)</b><br>
<img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/asset/epoch_change_infer_at_start.png" width="1024" height="auto"><br>
<br>
<b>Epoch_change_inference output at middlepoint (epoch 18,19,20)</b><br>
<img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/asset/epoch_change_infer_at_middle.png" width="1024" height="auto"><br>
<br>

<b>Epoch_change_inference output at ending (epoch 38,39,40)</b><br>
<img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/asset/epoch_change_infer_at_end.png" width="1024" height="auto"><br>
<br>
In this experiment, the training process was stopped at epoch 40 by EarlyStoppingCallback.<br><br>
<img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/asset/train_console_output_at_epoch40.png" width="1024" height="auto"><br>
<br>
<a href="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/eval/train_metrics.csv">train_metrics.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/eval/train_metrics.png" width="520" height="auto"><br>
<br>
<a href="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/eval/train_losses.csv">train_losses.csv</a><br>
<img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/eval/train_losses.png" width="520" height="auto"><br>
<br>
<h3>
4 Evaluation
</h3>
Please move to <b>./projects/TensorFlowFlexUNet/Rice-Leaf-Disease</b> folder,<br>
and run the following bat file to evaluate the TensorFlowUNet model for Rice-Leaf-Disease-Images.<br>
<pre>
./2.evaluate.bat
</pre>
This simply runs the following command.
<pre>
python ../../../src/TensorFlowFlexUNetEvaluator.py ./train_eval_infer_aug.config
</pre>

Evaluation console output:<br>
<img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/asset/evaluate_console_output_at_epoch40.png" width="1024" height="auto">
<br><br>Image-Segmentation-Rice-Leaf-Disease-Images

<a href="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/evaluation.csv">evaluation.csv</a><br>
The loss (categorical_crossentropy) to this Rice-Leaf-Disease-Images/test was not low, but dice_coef_multiclass 
was high, as shown below.
<br>
<pre>
categorical_crossentropy,0.0641
dice_coef_multiclass,0.9702
</pre>
<br>
<h3>
5 Inference
</h3>
Please move to <b>./projects/TensorFlowFlexUNet/Rice-Leaf-Disease</b> folder<br>
,and run the following bat file to infer segmentation regions for images using the Trained-TensorFlowUNet model for Rice-Leaf-Disease-Images.<br>
<pre>
./3.infer.bat
</pre>
This simply runs the following command.
<pre>
python ../../../src/TensorFlowFlexUNetInferencer.py ./train_eval_infer_aug.config
</pre>
<hr>
<b>mini_test_images</b><br>
<img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/asset/mini_test_images.png" width="1024" height="auto"><br>
<b>mini_test_mask(ground_truth)</b><br>
<img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/asset/mini_test_masks.png" width="1024" height="auto"><br>

<hr>
<b>Inferred test masks</b><br>
<img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/asset/mini_test_output.png" width="1024" height="auto"><br>
<br>
<hr>
<b>Enlarged images and masks for Rice Leaf Disease Images</b><br>
As shown below, the inferred masks predicted by our segmentation are somewhat similar to the ground truth masks,
 but differ in the details.<br><br>
 <b>class_color_map={Bacterialblight: yellow, Blast: green, Brownspot: red, Tungro: magenta}</b><br><br>
<table>
<tr>
<th>Image</th>
<th>Mask (ground_truth)</th>
<th>Inferred-mask</th>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/mini_test/images/BACTERAILBLIGHT3_021.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/mini_test/masks/BACTERAILBLIGHT3_021.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/mini_test_output/BACTERAILBLIGHT3_021.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/mini_test/images/BACTERIALBLIGHT_114.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/mini_test/masks/BACTERIALBLIGHT_114.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/mini_test_output/BACTERIALBLIGHT_114.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/mini_test/images/BLAST3_044.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/mini_test/masks/BLAST3_044.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/mini_test_output/BLAST3_044.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/mini_test/images/BLAST6_040.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/mini_test/masks/BLAST6_040.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/mini_test_output/BLAST6_040.png" width="320" height="auto"></td>
</tr>

<tr>
<td><img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/mini_test/images/BROWNSPOT2_074.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/mini_test/masks/BROWNSPOT2_074.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/mini_test_output/BROWNSPOT2_074.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/mini_test/images/BROWNSPOT5_040.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/mini_test/masks/BROWNSPOT5_040.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/mini_test_output/BROWNSPOT5_040.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/mini_test/images/TUNGRO1_242.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/mini_test/masks/TUNGRO1_242.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/mini_test_output/TUNGRO1_242.png" width="320" height="auto"></td>
</tr>
<tr>
<td><img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/mini_test/images/TUNGRO3_113.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/mini_test/masks/TUNGRO3_113.png" width="320" height="auto"></td>
<td><img src="./projects/TensorFlowFlexUNet/Rice-Leaf-Disease/mini_test_output/TUNGRO3_113.png" width="320" height="auto"></td>
</tr>
</table>
<hr>
<br>
<h3>
References
</h3>

<b>1. TensorFlow-FlexUNet-Image-Segmentation-Model </b><br>
Toshiyuki Arai<br>
<a href="https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model">
https://github.com/sarah-antillia/TensorFlow-FlexUNet-Image-Segmentation-Model
</a>
