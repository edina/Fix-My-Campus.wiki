### Populate Buildings ElasticSearch Index and Loopback image container

Look at PopulateElasticSearch.py - change ES_HOST and API_BASE_URL to point to the correct instances of Elasticsearch and Loopback.  Note the app currently uses those hosted on dlib-brown.


### Loopback API install and deploy steps
```
sudo yum -y install epel-release
sudo sed -i "s/mirrorlist=https/mirrorlist=http/" /etc/yum.repos.d/epel.repo
sudo yum -y install nodejs
sudo yum -y install npm

# Install strongloop pm on server
sudo npm install -g strong-pm
sudo sl-pm-install --upstart=0.6

# Start it
sudo /sbin/initctl start strong-pm   
   
# Check logs
tail -f /var/log/messages

# Package a project (from local machine)
slc build --install --scripts --pack

# Deploy 
slc deploy http://localhost:8701/ ../estates-api-1.0.0.tgz

# Change profile
slc ctl -C http://localhost:8701/   env-set estates-api NODE_ENV=production  

# To Add a new image container
 curl -X POST http://dlib-brown.edina.ac.uk/api/images  -H Content-Type:application/json -d '{ "name": "newImageContainer" }'

# to post an image to the new container
curl -F "document=@1.jpg"  http://dlib-brown.edina.ac.uk/api/images/newImageContainer/upload 


```

See the [Loopback Deploy Documentation](https://docs.strongloop.com/display/public/LB/Deploying+your+application) and  [Deploying in production](http://strong-pm.io/prod/) for further information.