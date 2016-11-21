#mkdir /etc/gitlab/ssl
#chmod 700 /etc/gitlab/ssl
#cp luck.crt luck.key /etc/gitlab/ssl/

编辑/etc/gitlab/gitlab.rb文件,修改成:

external_url"https://www.abc.com"
nginx['redirect_http_to_https']=true
nginx['ssl_certificate']="/etc/gitlab/ssl/luck.crt"
nginx['ssl_certificate_key']="/etc/gitlab/ssl/luck.key"

gitlab-ctlreconfigure