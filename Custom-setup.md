

For scaling I used a slightly different configuration than the one suggested in the vagrant project.


-- both the datasource and tileserver project are cloned as subfolders of /var/tiles
-- There is a .wsgi file and an apache site.conf file and we run the server as an apache mod_wsgi server
-- the varnish config is therefor slightly different.




Sofware install:

also:

sudo apt-get install libapache2-mod_wsgi redis-server

(in the chef packages its called redis, not sure how come)


To install varnish 4.0 do:

`sudo apt-get install apt-transport-https`
`sudo curl https://repo.varnish-cache.org/ubuntu/GPG-key.txt | apt-key add -`
`echo "deb https://repo.varnish-cache.org/ubuntu/ trusty varnish-4.0" >> /etc/apt/sources.list.d/varnish-cache.list`
`sudo apt-get update`
`sudo apt-get install varnish`





