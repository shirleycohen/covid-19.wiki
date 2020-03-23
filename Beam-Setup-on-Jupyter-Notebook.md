1. Create a python virtual environment and install apache beam:

$ pip install --user virtualenv
$ virtualenv -p python3 venv
$ source venv/bin/activate
$ pip install apache-beam[gcp]
$ pip install apache-beam[interactive]

2. Install an ipykernel:
$ source venv/bin/activate
$ python -m pip install ipykernel
$ python -m ipykernel install --user --name beam_venv_kernel --display-name "Python (beam_venv)"
$ jupyter kernelspec list

Make sure you see beam_venv_kernel in the list of available kernels:

Available kernels:
beam_venv_kernel /home/jupyter/.local/share/jupyter/kernels/beam_venv_kernel
python2 /home/jupyter/beam_venv_dir/share/jupyter/kernels/python2
python3 /usr/local/share/jupyter/kernels/python3

Note: To run a beam pipeline from a notebook, choose the beam_venv_kernel kernel from the Kernel menu.

3. Test your Apache Beam setup by running the Wordcount example:

python -m apache_beam.examples.wordcount --output wordcount.out
If you see any errors in stdout, stop and debug.
Open wordcount.out-00000-of-00001 and examine the output
