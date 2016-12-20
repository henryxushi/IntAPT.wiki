The IntAPT package is developed and tested on Linux (Ubuntu) OS. The code is freely available under the [MIT License](http://opensource.org/licenses/MIT).

### Building from source 
1. Install the prerequisite packages or libraries: [Boost] (http://www.boost.org/), [Eigen](http://eigen.tuxfamily.org/) and [Bamtools](https://github.com/pezmaster31/bamtools). Please follow the instructions on the official website to install the packages. After installation, please make sure the installed libraries are in the system library path. If not, please add the library paths to environment variable (i.e. LD_LIBRARY_PATH in Ubuntu). 
1. IntAPT needs to use some widely used software for preprocessing. Install the [CEM](http://alumni.cs.ucr.edu/~liw/cem.html) package and [samtools](http://www.htslib.org/). If the installed software is not in your system path, there are two options: a. add the path to the software to your system variable PATH, b. specify the path to the software in the options of IntAPT.
1. The codes can be downloaded through https://github.com/henryxushi/IntAPT/archive/master.zip or `git clone 
https://github.com/henryxushi/IntAPT.git`
1. Open a terminal and enter your `src` directory. Build the software by typing `make`