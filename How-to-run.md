You can find demo launch files under 
```
cd aerial_mapper_demos/scripts/
```

To launch the node, type e.g.:
```
roslaunch 0-synthetic-cadastre-dsm.launch
```
### Datasets
#### (Semi-)Synthetic Dataset "Cadastre"
A (semi-)synthetic sample dataset can be downloaded [here](http://timohinzmann.com/datasets/fsr/cadastre_gray.tar.gz). The dataset contains 428 images, the true body poses and a camera calibration file. The underlying mesh is generated with [Pix4D](https://support.pix4d.com/hc/en-us/articles/202561399-Example-Datasets-Available-for-Download-Cadastre-).

#### Real-World Dataset "Rafz"
A real-world sample dataset can be downloaded [here](http://timohinzmann.com/datasets/fsr/rafz_gray.tar.gz). The dataset contains 249 images, the estimates body poses and a camera calibration file. The poses were estimated using the framework (isam2) as described in [[1 Mapping on the Fly]](http://www.timohinzmann.com/publications/fsr_2017_hinzmann.pdf).