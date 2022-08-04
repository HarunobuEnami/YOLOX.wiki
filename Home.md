Welcome to the YOLOX wiki!

gpuに依存しないモデルを作成するため，実際に使用するリポジトリはこのDockerfileで入るYOLOXではなくhttps://github.com/HarunobuEnami/new_YOLOX を使う．また，データ消失防止の為必ず-v でマウントしておく．/workspaceは使わない．
docker run  --gpus all --shm-size 8g(←ここは搭載メモリに応じてできるだけ多くする)  -v /tmp/.X11-unix:/tmp/.X11-unix -e DISPLAY=$DISPLAY -it (調べたimageid)で起動できる．また，-vオプションで必要なところにマウントすること．