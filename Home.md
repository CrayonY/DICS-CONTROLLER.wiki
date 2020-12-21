Welcome to the DICS-CONTROLLER wiki!
# 上传目录下所有文件
scp -r  目录 root@10.50.198.241:/root

# 上传单独文件
scp demo.py root@10.50.198.241:/root


nohup python -u demo.py > python.out 2>&1 &
-u 就是指定实时的日志输出目录，而 & 符号是使程序在后台运行，一边运行还可以一边查看日志输出文件，
这里的 robot.log 就是我们的日志输出文件。

还有一个问题，我想停止机器人怎么办？可以使用这个命令

kill PID
这里 PID 为 linux 系统上的进程号，要想停止哪个后台程序就填上它对应的 PID 即可，查看 PID

ps -ef | grep python

# 解压
tar -zxvf psutil-5.7.2.tar.gz
cd psutil-2.1.3/
# 记录安装路径
python setup.py install --record record.txt
# 卸载安装包
cat record.txt |xargs rm -rf
# 记录文件夹下的东西
ls -lia > ./pkgs_rec.log




# 上传文件 xxxx 到 host1 的 /tmp 目录
rsync -avz /tmp/xxxx name1@host1:/tmp
# 下载文件 xxx 到本地的 /tmp 目录
rsync -avz name1@host1:/tmp/xxx /tmp

eg:rsync -avz python-moudles root@10.50.198.245:/root

# 新建文件夹
 mkdir sync
 