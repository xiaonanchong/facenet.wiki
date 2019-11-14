Welcome to the facenet wiki!
for N in {1..4}; do \
> python3 facenet/src/align/align_dataset_mtcnn.py \
> /media/anjie/cxn/datasets/lfw/raw \
> /media/anjie/cxn/datasets/lfw/lfw_mtcnnpy_160 \
> --image_size 160 \
> --margin 32 \ 
> --random_order \
> --gpu_memory_fraction 0.25 \
> & done
