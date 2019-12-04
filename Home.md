http://c.biancheng.net/view/2716.html     #绘图参考文档

解决中文无法显示问题

from pylab import mpl

#mpl.rcParams['font.sans-serif'] = ['SimHei']

mpl.rcParams['font.sans-serif'] = ['Microsoft YaHei']   # 指定默认字体：解决plot不能显示中文问题

#mpl.rcParams['axes.unicode_minus'] = Fals  # 解决保存图像是负号'-'显示为方块的问题
