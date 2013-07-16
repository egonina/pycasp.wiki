Since this is research code and is currently being developed and improved, we list here issues that you may encounter and some fixes that can help you get around them (at least for now). Resolving these issues is work in progress and we will update this list accordingly.

### Using multiple CUDA devices

If you are using the CUDA backend and you have multiple GPUs, you can set the CUDA device ID to run the code on by modifying the .asp_config.yml file. Currently, the setup is such that Asp sets the cuda_device_id to the id specified in the specializer that is **last imported** in the python script. For example, if your `.asp_config.yml` file looks like this (note the two different device IDs specified):

          GMM:
            autotune: False
            name_of_backend_to_use: "cuda"
            template_path: "/home/egonina/pycasp/specializers/gmm/"
            cuda_device_id: 0
          SVM:
            autotune: False
            name_of_backend_to_use: "cuda"
            template_path: "/home/egonina/pycasp/specializers/svm/"
            cuda_device_id: 1

The device that is used to run *both* specializers depends on the order of imports. I.e. if in the python script you have:

`from gmm_specializer.gmm import *`

`from svm_specializer.svm import *`

The device that the rest of the code run will be device 1 (from SVM setting). If you have:

`from svm_specializer.svm import *`

`from gmm_specializer.gmm import *`

The device will be set to 0 (from the GMM setting). This is due to the fact that cuda_set_device_id() gets called at the import of the specializers, and there is one CUDA configuration underlying the specializers, i.e. only one device ID can be set active at an execution of a CUDA program.

We recommend always using one device ID to run both specializers to avoid confusion.

**NOTE** that you can use the Cilk backend for the GMM specializer and CUDA backend for the SVM specializer in the same application. Use the .asp_config.yml to set the appropriate backends and you should be good to go.