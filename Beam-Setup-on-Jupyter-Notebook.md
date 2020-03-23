1. Create a python virtual environment and install apache beam:

`$ pip install --user virtualenv`<br>
`$ virtualenv -p python3 venv`<br>
`$ source venv/bin/activate`<br>
`$ pip install apache-beam[gcp]`<br>
`$ pip install apache-beam[interactive]`<br>

2. Install an ipykernel:
`$ source venv/bin/activate`<br>
`$ python -m pip install ipykernel`<br>
`$ python -m ipykernel install --user --name beam_venv_kernel --display-name "Python (beam_venv)"`<br>
`$ jupyter kernelspec list`<br>

Make sure you see beam_venv_kernel in the list of available kernels:

`beam_venv_kernel /home/jupyter/.local/share/jupyter/kernels/beam_venv_kernel`<br>
`python2 /home/jupyter/beam_venv_dir/share/jupyter/kernels/python2`<br>
`python3 /usr/local/share/jupyter/kernels/python3`<br>

Note: To run a beam pipeline from a notebook, choose the `beam_venv_kernel` kernel from the Kernel menu.

3. Test your Apache Beam setup by running the Wordcount example:

`python -m apache_beam.examples.wordcount --output wordcount.out`<br>

If you see any errors in stdout, stop and debug.<br>
Open `wordcount.out-00000-of-00001` and examine the output
