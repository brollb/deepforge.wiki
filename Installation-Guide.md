Note: This is still a work in progress and should be considered incomplete. Suggestions, requests, etc, are welcome.

# Preinstallation
## Installing dependencies
The following dependencies are required. However, it is worth noting that the following items do not need to reside on the same machine
+ NodeJS v4.1.1
+ MongoDB v3.0.7
+ Caffe

# Installation
## MongoDB
Download and install from the [website](https://www.mongodb.org/). If you are planning on running MongoDB locally on the same machine as DeepForge, simply start `mongod` and continue to setting up DeepForge.

If you are planning on running MongoDB remotely, set the environment variable "MONGO_URI" to the URI of the Mongo instance that DeepForge will be using:

```
MONGO_URI="mongodb://pathToMyMongo.com:27017/myCollection" npm start
```

## DeepForge Server
First, clone the repository:

```
git clone https://github.com/brollb/deepforge
```

Then install the project dependencies:

```
npm install
```

Finally, start with `npm start` and navigate to `http://localhost:8080` to start using DeepForge!

## DeepForge Worker
Before you can perform any training or classification, you have to set up a DeepForge worker. DeepForge workers are slave machines connected to DeepForge which execute the provided jobs. This allows the jobs to access the GPU, etc, and provides a number of benefits over trying to perform deep learning tasks in the browser.

The DeepForge Worker is required to have [Caffe](http://caffe.berkeleyvision.org/installation.html), Python (python2) and PyCaffe (python bindings for Caffe) set up. This will likely require adding the `CAFFE_ROOT/python` path to your `PYTHONPATH`. After you have these set up, you can verify that the caffe bindings work by creating a python file with the following and trying to run it:

```
import caffe
print("Python bindings for Caffe are working")
```

Once Caffe is set up on the slave machine, clone the DeepForge project, install the DeepForge dependencies:

```
git clone https://github.com/brollb/deepforge
cd deepforge
npm install
```

and start the worker

```
npm run worker
```

Note: If you are running the worker on a different machine, put the address of the DeepForge server as an argument to the command. For example:

```
npm run worker http://myaddress.com:1234
```
