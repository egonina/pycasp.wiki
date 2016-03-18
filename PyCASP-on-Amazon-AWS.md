# Installing PyCASP on an Amazon AWS Instance

Amazon Web Services (AWS) allows a user to "rent" a virtual machine (i.e. an _instance_). A subset of instance  types (i.e. [g2.2xlarge](http://aws.amazon.com/ec2/instance-types/) and g2.8xlarge) include NVIDIA CUDA processor. For a reasonable price (less than a dollar per hour), a user can spin up an instance and install PyCASP for testing.

This How-to assumes familiarity with AWS, Linux, Python, and vim.

* log into the [Amazon AWS Console](https://aws.amazon.com/)
* launch an EC2 instance
* select **Ubuntu Server 14.04 LTS (HVM), SSD Volume Type - ami-fce3c696** (AMI may be different for regions other than _us-east-1_)
* choose **g2.2xlarge**
* click **Next: Configure Instance Details**
* click **Next: Add Storage**
* increase the storage on the root disk to **25GB**
* click **Review and Launch**
* click **Launch**
* select the correct keypair, check the acknowledgement box, and choose **Launch Instances**
* log into your instance
  * use your keypair
  * log in as user _ubuntu_
  * use the instance's _Public IP_ address, available from the _EC2 Dashboard_.
* for example, my command to log in is: `ssh -i ~/.ssh/aws.pem ubuntu@52.23.10.10`

```bash
sudo apt-get update
sudo apt-get -y install subversion gfortran python-dev git \
  libncurses-dev dpkg-dev apt-file libboost1.55-dev \
  libboost-python1.55-dev silversearcher-ag python-pip \
  python-matplotlib python-scipy python-numpy python-h5py \
  zip unzip
sudo apt-file update
```
* Build a custom kernel:

```bash
apt-get source linux-image-3.13.0-74-generic
cd linux-3.13.0/
cp /boot/config-3.13.0-74-generic .config
vim Makefile
  EXTRAVERSION = -blabbertabber
time make -j16  # ~22 minutes
# Take the stack protection default.
time sudo make modules_install # 3 minutes
time sudo make install
sudo vim /boot/grub/menu.lst
  title           Ubuntu 14.04.3 LTS, kernel 3.13.11-blabbertabber
  root            (hd0)
  kernel          /boot/vmlinuz-3.13.11-blabbertabber root=LABEL=cloudimg-rootfs ro console=hvc0
  initrd          /boot/initrd.img-3.13.11-blabbertabber
# vim command:  :%s/3.13.0-74-generic/3.13.11-blabbertabber/gc
sudo shutdown -r now
```
* after the instance has rebooted, ssh-in again:

```bash
uname -a # make sure it’s the new kernel
```
* configure CUDA:

```bash
# ENV settings for CUDA
cat >> ~/.profile <<EOF
# CUDA settings; we assume MANPATH & LD_LIBRARY_PATH weren’t previously set
export CUDA_HOME=/usr/local/cuda
export LD_LIBRARY_PATH=\${CUDA_HOME}/lib64
export MANPATH=\${CUDA_HOME}/doc/man
PATH=\${CUDA_HOME}/bin:\${PATH}
EOF

# Installation Instructions for CUDA on Ubuntu 14.04:
# fixes: # ERROR: You asked for a CUDA backend but no compiler was found or no cuda device are detected by the CUDA driver.
curl -OL http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1404/x86_64/cuda-repo-ubuntu1404_7.5-18_amd64.deb
sudo dpkg -i cuda-repo-ubuntu1404_7.5-18_amd64.deb
sudo apt-get update
sudo apt-get install -y cuda
sudo shutdown -r now # removes nouveau kernel driver
```

```bash
lsmod | egrep "nvidia|nouveau" # should see “nvidia” but not “nouveau”
# pip list # ignore SNIMissingWarning
```

* fix `mock requires setuptools>=17.1. Aborting installation`

```bash
sudo pip install setuptools --upgrade
```
* fix :  `No such file or directory: '/disk1/home_user/egonina/pycasp/specializers/gmm/templates/em_base_helper_funcs.mako'`

```bash
sudo mkdir -p /disk1/home_user/egonina/
sudo ln -s ~/pycasp /disk1/home_user/egonina/
```
* fix `undefined symbol: cublasSgemm`

```bash
cat > ~/.aksetup-defaults.py <<EOF
CUDADRV_LIBNAME = [ 'cuda', 'cublas' ]
EOF
```
* install PyCASP (but don't run tests yet)

```bash
git clone https://github.com/egonina/pycasp.git
cd pycasp
vim setup.py
  #import distribute_setup
  #distribute_setup.use_setuptools()
sudo python setup.py install
cp .asp_config.yml ~
```
* fix `AttributeError: 'unicode' object has no attribute 'fdecl'`

```bash
mkdir /tmp/asp
pushd /tmp/asp
unzip /usr/local/lib/python2.7/dist-packages/asp-0.1.2.4-py2.7.egg
# https://tyro2tiger.wordpress.com/2014/10/07/sid-pycasp-installation/
vim asp/jit/asp_module.py
  :%s/\(isinstance.*\)str/\1basestring/gc
sudo zip -r /usr/local/lib/python2.7/dist-packages/asp-0.1.2.4-py2.7.egg .
popd
```
* run PyCASP's tests:

```
./run_all_tests.sh
```