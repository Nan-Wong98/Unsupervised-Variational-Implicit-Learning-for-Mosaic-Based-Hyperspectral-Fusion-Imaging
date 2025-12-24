# Train Command Line
## CAVE with noise_info: 0.01~0.05
``` 
>>>> demosaic: python train_demosaic_simulate.py --idx 1 --data_path /data/wangn/DataSet --dataset CAVE --epochs 1000 --train_size 64 --stride 32 --batch_size 1 --lr_decay --save_freq 50 --device 1 --noise_level 0.01 0.05

>>>> pansharpening: python train_pansharpening_simulate.py --idx 2 --data_path /data/wangn/DataSet --dataset CAVE --epochs 100 --train_size 64 --stride 32 --batch_size 16  --resume_demosaic ./1/model/best_1009.pth --lr_decay --save_freq 5 --device 2 --noise_level 0.01 0.05
```

## ICVL with noise_info: 0.002~0.01
```
>>>> demosaic: python train_demosaic_simulate.py --idx 3 --data_path /data/wangn/DataSet --dataset ICVL --epochs 400 --train_size 64 --stride 32 --batch_size 16 --lr_decay --save_freq 50 --device 2 --noise_level 0.002 0.01

>>>> pansharpening: python train_pansharpening_simulate.py --idx 4 --data_path /data/wangn/DataSet --dataset ICVL --epochs 100 --train_size 64 --stride 64 --batch_size 16  --resume_demosaic ./3/model/best_160.pth --lr_decay --save_freq 5 --device 4 --noise_level 0.002 0.01
```

## realworld dataset
```
>>>> demosaic: python train_demosaic_realworld.py --idx 5 --data_path /data/wangn/DataSet --dataset real_world --epochs 500 --train_size 64 --stride 32 --batch_size 16 --lr_decay --save_freq 5 --visual --visual_freq 5 --device 2 --resume 40

>>>> pansharpening: python train_pansharpening_realworld.py --idx 6 --data_path /data/wangn/DataSet --dataset real_world --epochs 50 --train_size 64 --stride 64 --batch_size 16  --resume_demosaic ./5/model/best_499.pth --lr_decay --save_freq 5 --visual --visual_freq 5 --device 2
```

# Generate Command Line
## CAVE with noise_info: 0.01~0.05
```
>>>> all: python generate.py --idx 1 --simulate --mosaic_save --pan_save --demosaic_save --gt_save --data_path /data/wangn/DataSet --dataset CAVE --load_demosaic_model ./1/model/best_1009.pth --load_ps_model ./2/model/best_75.pth --noise_level 0.01 0.05

>>>> single: python generate.py --idx 1 --simulate --mosaic_save --pan_save --demosaic_save --gt_save --data_path /data/wangn/DataSet --dataset CAVE --load_demosaic_model ./1/model/best_1009.pth --load_ps_model ./2/model/best_75.pth --noise_level 0.01 0.05 --data_id watercolors_ms.mat
```

## ICVL with noise_info: 0.002~0.01
```
>>>> all: python generate.py --idx 1 --simulate --mosaic_save --pan_save --demosaic_save --gt_save --data_path /data/wangn/DataSet --dataset ICVL --load_demosaic_model ./3/model/best_160.pth --load_ps_model ./4/model/best_96.pth --noise_level 0.002 0.01

>>>> single: python generate.py --idx 1 --simulate --mosaic_save --pan_save --demosaic_save --gt_save --data_path /data/wangn/DataSet --dataset ICVL --load_demosaic_model ./3/model/best_160.pth --load_ps_model ./4/model/best_96.pth --noise_level 0.002 0.01 --data_id BGU_0522-1217.mat
```

## RealWorld
```
>>>> all: python generate.py --idx 1 --real_world --mosaic_save --pan_save --demosaic_save --data_path /data/wangn/DataSet --dataset real_world --load_demosaic_model ./5/model/best_499.pth --load_ps_model ./6/model/best_41.pth

>>>> single: python generate.py --idx 1 --real_world --mosaic_save --pan_save --demosaic_save --data_path /data/wangn/DataSet --dataset real_world --load_demosaic_model ./5/model/best_499.pth --load_ps_model ./6/model/best_41.pth --data_id 2.raw 16.raw 31.raw
```

# Test Command Line
## CAVE with noise_info: 0.01~0.05
```
python test.py --idx 1 --simulate --data_path ./CAVE/1/result/mat/
```

## ICVL with noise_info: 0.002~0.01
```
python test.py --idx 1 --simulate --data_path ./ICVL/1/result/mat/
```

## RealWorld
```
python test.py --idx 1 --real_world --data_path ./real_world/1/result/mat/ --patch_size 64
```

# Visualize Command Line
## CAVE with noise_info: 0.01~0.05
```
>>>> fused: python visualize.py --visual_task rgb --spatial_ratio 8 --mat_path ./CAVE/1/result/mat/fused/ --save_path ./CAVE/1/result/rgb/fused/ --data_type fused --data_id watercolors_ms.mat --detach --detach_size 50 50 --detach_coordinate 140 230 140 230 --boxcolor b --boxwidth 2

>>>> diff_map: python visualize.py --visual_task diffmap --spatial_ratio 8 --mat_path ./CAVE/1/result/mat/fused/ --mat_path_for_diff ./CAVE/1/result/mat/gt/ --save_path ./CAVE/1/result/rgb/diffmap/ --data_id watercolors_ms.mat --detach --detach_size 50 50 --detach_coordinate 140 230 140 230 --boxcolor b --boxwidth 2 --mae_level 64 --sam_level 64

>>>> up_mosaic: python visualize.py --visual_task rgb --spatial_ratio 8 --mat_path ./CAVE/1/result/mat/mosaic/ --save_path ./CAVE/1/result/rgb/upmosaic/ --data_type upmosaic --data_id watercolors_ms.mat --detach --detach_size 50 50 --detach_coordinate 140 230 140 230 --boxcolor b --boxwidth 2

>>>> pan: python visualize.py --visual_task rgb --spatial_ratio 8 --mat_path ./CAVE/1/result/mat/pan/ --save_path ./CAVE/1/result/rgb/pan/ --data_type pan --data_id watercolors_ms.mat --detach --detach_size 50 50 --detach_coordinate 140 230 140 230 --boxcolor b --boxwidth 2

>>>> gt: python visualize.py --visual_task rgb --spatial_ratio 8 --mat_path ./CAVE/1/result/mat/gt/ --save_path ./CAVE/1/result/rgb/gt/ --data_type mosaic --data_id watercolors_ms.mat --detach --detach_size 50 50 --detach_coordinate 140 230 140 230 --boxcolor b --boxwidth 2
```

## ICVL with noise_info: 0.002~0.01
```
>>>> fused: python visualize.py --visual_task rgb --spatial_ratio 8 --mat_path ./ICVL/1/result/mat/fused/ --save_path ./ICVL/1/result/rgb/fused/ --data_type fused --data_id BGU_0522-1217.mat --detach --detach_size 128 128 --detach_coordinate 570 240 570 240 --boxcolor b --boxwidth 5

>>>> diff_map: python visualize.py --visual_task diffmap --spatial_ratio 8 --mat_path ./ICVL/1/result/mat/fused/ --mat_path_for_diff ./ICVL/1/result/mat/gt/ --save_path ./ICVL/1/result/rgb/diffmap/ --data_id BGU_0522-1217.mat --detach --detach_size 128 128 --detach_coordinate 570 240 570 240 --boxcolor b --boxwidth 5 --mae_level 32 --sam_level 32

>>>> up_mosaic: python visualize.py --visual_task rgb --spatial_ratio 8 --mat_path ./ICVL/1/result/mat/mosaic/ --save_path ./ICVL/1/result/rgb/upmosaic/ --data_type upmosaic --data_id BGU_0522-1217.mat --detach --detach_size 128 128 --detach_coordinate 570 240 570 240 --boxcolor b --boxwidth 5

>>>> pan: python visualize.py --visual_task rgb --spatial_ratio 8 --mat_path ./ICVL/1/result/mat/pan/ --save_path ./ICVL/1/result/rgb/pan/ --data_type pan --data_id BGU_0522-1217.mat --detach --detach_size 128 128 --detach_coordinate 570 240 570 240 --boxcolor b --boxwidth 5

>>>> gt: python visualize.py --visual_task rgb --spatial_ratio 8 --mat_path ./ICVL/1/result/mat/gt/ --save_path ./ICVL/1/result/rgb/gt/ --data_type mosaic --data_id BGU_0522-1217.mat --detach --detach_size 128 128 --detach_coordinate 570 240 570 240 --boxcolor b --boxwidth 5
```

## real-world
```
>>>> fused: python visualize.py --visual_task rgb --spatial_ratio 8 --mat_path ./real_world/1/result/mat/fused/ --save_path ./real_world/1/result/rgb/fused/ --data_id 2.mat --data_type fused --detach --detach_size 128 128 --detach_coordinate 860 510 860 510 --boxwidth 5 --boxcolor b

>>>> fused: python visualize.py --visual_task rgb --spatial_ratio 8 --mat_path ./real_world/1/result/mat/fused/ --save_path ./real_world/1/result/rgb/fused/ --data_id 16.mat --data_type fused --detach --detach_size 128 128 --detach_coordinate 750 1170 750 1170 --boxwidth 5 --boxcolor b

>>>> fused: python visualize.py --visual_task rgb --spatial_ratio 8 --mat_path ./real_world/1/result/mat/fused/ --save_path ./real_world/1/result/rgb/fused/ --data_id 31.mat --data_type fused --detach --detach_size 128 128 --detach_coordinate 460 1170 460 1170 --boxwidth 5 --boxcolor b


>>>> pan: python visualize.py --visual_task rgb --spatial_ratio 8 --mat_path ./real_world/1/result/mat/pan/ --save_path ./real_world/1/result/rgb/pan/ --data_id 1.mat --data_type pan --detach --detach_size 128 128 --detach_coordinate 1780 270 1780 270 --boxwidth 5 --boxcolor b

>>>> pan: python visualize.py --visual_task rgb --spatial_ratio 8 --mat_path ./real_world/1/result/mat/pan/ --save_path ./real_world/1/result/rgb/pan/ --data_id 16.mat --data_type pan --detach --detach_size 128 128 --detach_coordinate 750 1170 750 1170 --boxwidth 5 --boxcolor b

>>>> pan: python visualize.py --visual_task rgb --spatial_ratio 8 --mat_path ./real_world/1/result/mat/pan/ --save_path ./real_world/1/result/rgb/pan/ --data_id 31.mat --data_type pan --detach --detach_size 128 128 --detach_coordinate 460 1170 460 1170 --boxwidth 5 --boxcolor b


>>>> upmosaic: python visualize.py --visual_task rgb --spatial_ratio 8 --mat_path ./real_world/1/result/mat/mosaic/ --save_path ./real_world/1/result/rgb/upmosaic/ --data_id 2.mat --data_type upmosaic --detach --detach_size 128 128 --detach_coordinate 1780 270 1780 270 --boxwidth 5 --boxcolor b

>>>> upmosaic: python visualize.py --visual_task rgb --spatial_ratio 8 --mat_path ./real_world/1/result/mat/mosaic/ --save_path ./real_world/1/result/rgb/upmosaic/ --data_id 16.mat --data_type upmosaic --detach_size 128 128 --detach --detach_coordinate 750 1170 750 1170 --boxwidth 5 --boxcolor b

>>>> upmosaic: python visualize.py --visual_task rgb --spatial_ratio 8 --mat_path ./real_world/1/result/mat/mosaic/ --save_path ./real_world/1/result/rgb/upmosaic/ --data_id 31.mat --data_type upmosaic --detach --detach_size 128 128 --detach_coordinate 460 1170 460 1170 --boxwidth 5 --boxcolor b
```