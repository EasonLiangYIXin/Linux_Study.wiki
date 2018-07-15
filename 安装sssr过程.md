    1  sudo apt install python3-pip
    2  sudo dpkg --configure -a
    3  sudo apt install python3-pip
    4  pip3 install https://github.com/shadowsocks/shadowsocks/archive/master.zip
    5  sudo ssserver --version
    6  sudo mkdir /etc/shadowsocks
    7  vim /etc/shadowsocks/config.json
    8  ifconfig
    9  ssserver -c /etc/shadowsocks/config.json
   10  vim /etc/systemd/system/shadowsocks-server.service
   11  sudo systemctl start shadowsocks-ser
   12  sudo systemctl start shadowsocks-server
   13  sudo systemctl enable shadowsocks-server
   14  uname -r
   15  sudo apt update
   16  sudo apt-cache showpkg linux-image
   17  sudo apt install linux-image-4.10.0-22-generic
   18  sudo reboot
   19  sudo purge-old-kernels
   20  username -r
   21  uname -r
   22  lsmod | grep bbr
   23  modprobe tcp_bbr
   24  echo "tcp_bbr" >> /etc/modules-load.d/modules.conf
   25  echo "net.core.default_qdisc=fq" >> /etc/sysctl.conf
   26  echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.conf
   27  sysctl -p
   28  sysctl net.ipv4.tcp_available_congestion_control
   29  sysctl net.ipv4.tcp_congestion_control
   30  ps -aux | grep ssr
   31  sudo systemctl enable shadowsocks-server
   32  sudo systemctl start shadowsocks-server
   33  sudo systemctl stop shadowsocks-server
   34  nohup sudo systemctl start shadowsocks-server
   35  ps -aux | grep ss
   36  ps -aux | grep ss
   37  netstate
   38  nestate
   39  netstat -a 
   40  netstat -nulp
   41  ps -aux | ss
   42  ps -aux | ssr
   43  ps -aux | grep ssr
   44  ps -aux | grep s
   45  history
