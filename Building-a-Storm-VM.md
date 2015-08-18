## Building a remote Storm cluster on a Virtual Machine

Guided by http://storm.apache.org/documentation/Setting-up-a-Storm-cluster.html

1. Launch a vagrant VM with 64-bit Ubuntu 14.04:

 Install VirtualBox and Vagrant.

 Create a folder for your vm:

 ```
 ~ me$ mkdir vm
 ~ me$ cd vm
vm $ mkdir vagrant_data
 ```

 Create a file `Vagrantfile` with these contents (commented lines removed for brevity):

 ```
 VAGRANTFILE_API_VERSION = "2"

 Vagrant.configure(VAGRANTFILE_API_VERSION) do |config|
         config.vm.box = "trusty64"
         config.vm.box_url = "https://cloud-images.ubuntu.com/vagrant/trusty/current/trusty-server-cloudimg-amd64-vagrant-disk1.box"
         config.vm.network "private_network", ip: "192.168.33.122"
         config.vm.synced_folder "./vagrant_data", "/vagrant_data"
         config.vm.provider "virtualbox" do |vb|
                 vb.customize ["modifyvm", :id, "--memory", "4096"]
         end
 end
 ```

 Launch the vm:

 ```
 /Projects/vm/storm$ vagrant up --provider=virtualbox
 ```

 SSH into the vm:

 ```
 /Projects/vm/storm$ vagrant ssh
 ```

1. Install Zookeeper (here showing a stand-alone setup):

 Following steps from: http://zookeeper.apache.org/doc/r3.3.3/zookeeperStarted.html#sc_InstallingSingleMode

 ```
 /home/vagrant$ wget http://www.poolsaboveground.com/apache/zookeeper/zookeeper-3.4.6/zookeeper-3.4.6.tar.gz
 /home/vagrant$ mkdir zookeeper
 /home/vagrant$ tar xvf zookeeper-3.4.6.tar.gz -C zookeeper —strip-components=1
 /home/vagrant$ cd zookeeper
 /home/vagrant/zookeeper$ mkdir data
 ```

 Create zoo.cfg with these contents:

 ```
 tickTime=2000
 dataDir=/home/vagrant/zookeeper/data
 clientPort=2181
 ```

1. Download a Storm release tarball (URL shown here from one of Apache's mirror sites):

 ```
 /home/vagrant$ wget http://download.nextag.com/apache/incubator/storm/apache-storm-0.9.2-incubating/apache-storm-0.9.2-incubating.tar.gz
 ```

 Create a new directory and unpack the tarball there:

 ```
 /home/vagrant$ mkdir storm
 /home/vagrant$ tar xvf apache-storm-0.9.2-incubating.tar.gz -C storm --strip-components=1
 ```

1. Install the JDK 1.6 (here showing OpenJDK):

 ```
 /home/vagrant$ sudo apt-get install openjdk-6-jre
 ```

1. Specify where Storm should store state:

 ```
 home/vagrant/storm$ mkdir state
 ```

 Edit the default /home/vagrant/storm/conf/storm.yaml, adding this line:

 ```
 storm.local.dir: "/home/vagrant/storm/state”
 ```

1. Install and configure supervisor:

 Documentation at http://supervisord.org

 ```
 /home/vagrant$ sudo apt-get install supervisor
 ```

 Edit the /etc/supervisor/supervisor.conf file, adding:

 ```
 [program:storm-nimbus]
 command=/home/vagrant/storm/bin/storm nimbus

 [program:storm-supervisor]
 command=/home/vagrant/storm/bin/storm supervisor

 [program:storm-ui]
 command=/home/vagrant/storm/bin/storm ui

 [program:zookeeper]
 command=/home/vagrant/zookeeper/bin/zkServer.sh start-foreground
 stopasgroup=true
 autorestart=true
 stopsignal=KILL
 ```

 Reload supervisord process to pick up the new conf:

 ```
 $ sudo supervisorctl
 supervisor> reload
 ```

1. Finally, start Zookeeper and the 3 Storm processes configured in supervisor.conf:

 ```
 supervisor> start all
 ```
