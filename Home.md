### Populate Buildings ElasticSearch Index and Loopback image container

Look at PopulateElasticSearch.py - change ES_HOST and API_BASE_URL to point to the correct instances of Elasticsearch and Loopback.  Note the app currently uses those hosted on dlib-brown.


### Loopback API install steps
```
sudo yum -y install epel-release
sudo sed -i "s/mirrorlist=https/mirrorlist=http/" /etc/yum.repos.d/epel.repo
sudo yum -y install nodejs
sudo yum -y install npm
sudo npm install -g strong-pm
sudo npm install loopback-component-storage

#Install service
sudo sl-pm-install --upstart=0.6
sudo /sbin/initctl start strong-pm
curl 'localhost:8701'
# Check status with
sudo /sbin/initctl status strong-pm
#status
slc ctl -C http://localhost:8701/
```