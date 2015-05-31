### 一： 下载安装InfluxDb并启动
##### 1.1，在ubuntu上安装InfluxDb
```
  $ wget https://s3.amazonaws.com/influxdb/influxdb_latest_amd64.deb
  $ sudo dpkg -i influxdb_latest_amd64.deb
```
##### 1.2 ，启动inifluxdb服务
```
$ sudo /etc/init.d/influxdb start
Setting ulimit -n 65536
Starting the process influxdb [ OK ]
influxdb process was started [ OK ]
```
##### 1.3，在浏览器打开influx管理界面
启动后打开 web 管理界面 http://192.168.2.183:8083/ 默认用户名和密码是 root 和 root. 
InfluxDB 的 Web 管理界面端口是 8083，HTTP API 监听端口是 8086，如果需要更改这些默认设定，
修改 InfluxDB 的配置文件 /opt/influxdb/current/config.toml 后重启 InfluxDB 就可以了。

更多InfluxDB的相关信息：https://github.com/influxdb/influxdb/ 、http://influxdb.com/

### 二： 在.Net应用程序中使用Metric4Net
##### 2.1 在Global.cs 文件中编码，如：
```
void Application_Start(object sender, EventArgs e)
 {
   Metric.Config.WithReporting(report => report.WithInfluxDb("192.168.49.129", 8086, "root", "root", "metrics", TimeSpan.FromSeconds(1)));
 }
```
##### 2.2 在需要打点的地方编码，如：
```
   Metric.Point("this_is_metric_name", 100);
```
### 三： 在dashbord 中展示数据
##### 3.1 在ubuntu上安装grafana
```
$ wget https://grafanarel.s3.amazonaws.com/builds/grafana_2.0.2_amd64.deb
$ sudo apt-get install -y adduser libfontconfig
$ sudo dpkg -i grafana_2.0.2_amd64.deb
```
##### 3.2 启动grafana服务
可以默认配置，不要修改
```
$ sudo service grafana-server start
```
##### 3.3 在浏览器中打开grafana的管理界面
http://192.168.49.130:3000/
默认端口为3000

##### 3.4 点击左侧grafana->点击datasource配置InfluxDb

##### 3.5 配置图表，详细略
