Installation
============

.. note::

    Wheels are provided for common platforms (Linux, OSX, and Windows for x86-64
    and Arm64 where applicable), but other machines will have to build the wheel 
    from the source distribution. Building ``pylinearcapr`` involves compiling 
    LinearCapR, which requires a C++ compiler to be available on the local 
    machine.


PyPi
^^^^

``pylinearcapr`` is hosted on GitHub, but the easiest way to install it is to download
the latest release from its `PyPi repository <https://pypi.python.org/pypi/pylinearcapr>`_.
It will install all dependencies then install ``pylinearcapr`` either from a wheel if
one is available, or from source after compiling the Cython code :

.. code:: console

   $ pip install --user pylinearcapr


.. Conda
.. ^^^^^

.. `pylinearcapr` is also available as a `recipe <https://anaconda.org/bioconda/pylinearcapr>`_
.. in the `bioconda <https://bioconda.github.io/>`_ channel. To install, simply
.. use the ``conda`` installer:

.. .. code:: console

..    $ conda install -c bioconda pylinearcapr


.. Arch User Repository
.. ^^^^^^^^^^^^^^^^^^^^

.. A package recipe for Arch Linux can be found in the Arch User Repository
.. under the name `python-pylinearcapr <https://aur.archlinux.org/packages/python-pylinearcapr>`_.
.. It will always match the latest release from PyPI.

.. Steps to install on ArchLinux depend on your `AUR helper <https://wiki.archlinux.org/title/AUR_helpers>`_
.. (``yaourt``, ``aura``, ``yay``, etc.). For ``aura``, you'll need to run:

.. .. code:: console

..     $ aura -A python-pylinearcapr


GitHub + ``pip``
^^^^^^^^^^^^^^^^

If, for any reason, you prefer to download the library from GitHub, you can clone
the repository and install the repository by running (with the admin rights):

.. code:: console

   $ git clone --recursive https://github.com/althonos/pylinearcapr
   $ pip install --user ./pylinearcapr

.. caution::

    Keep in mind this will install always try to install the latest commit,
    which may not even build, so consider using a versioned release instead.


GitHub + ``setuptools``
^^^^^^^^^^^^^^^^^^^^^^^

If you do not want to use ``pip``, you can still clone the repository and
run the ``setup.py`` file manually, although you will need to install the
build dependencies (mainly `Cython <https://pypi.org/project/cython>`_):

.. code:: console

   $ git clone --recursive https://github.com/althonos/pylinearcapr
   $ cd pylinearcapr
   $ python setup.py build_ext
   # python setup.py install

.. Danger::

    Installing packages without ``pip`` is strongly discouraged, as they can
    only be uninstalled manually, and may damage your system.
