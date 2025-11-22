# 網頁用
## http server
sudo python3 -m http.server 80
## 啟動 tunnel
cloudflared tunnel run mrjialab

## service 檔
/etc/systemd/system/cloudflared-mrjialab.service

## nginx site
sudo nano /etc/nginx/sites-available/mrjialab
sudo nginx -t
sudo systemctl restart nginx
sudo systemctl enable nginx