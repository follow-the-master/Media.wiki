# yuv

yuv是一种真彩色的颜色空间.
其中y表示亮度,u表示色度,v表示浓度.

yuv的格式分两大类:

- packed
	- 连续交错格式,eg: yuvyuvyuvyuv
- planer(具体分两种)
  - yyyyyuuuuuvvvvv 平面存储格式
  - yyyyyuvuvuvuvuv 平面打包格式,uv是交错的

yuv的采样格式有多种,常用的有以下3类:

- yuv4:4:4 1个y对应1组uv分量
- yuv4:2:2 2个y对应1组uv分量
- yuv4:2:0 4个y对应1组uv分量

yuyv/uyvy/yvyu 属于packed格式,同时属于yuv422采样

yuv420p,后面特指planer,先y后u再v,提取比例是4:2:2

yv12/yu12,属于yuv420采样,属于3-planer(y连续,u连续,v也连续)

nv12/nv21,也属于yuv420采样,属于2-planer(y连续,后面的uv是交错的)

yuv420p,如果宽高是w/h,那么字节数应该是是1.5wh,
如果是yuv422p,则是2wh,如果是yuv444p,则是3wh.

所有提到的yuv3个分量,都是针对一帧的,在原始yuv数据中,
两帧的数据是连续的,每帧的数据格式就是按上面提到过的格式.