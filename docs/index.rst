PyLinearCapR |Stars|
====================

.. |Stars| image:: https://img.shields.io/github/stars/althonos/pylinearcapr.svg?style=social&maxAge=3600&label=Star
   :target: https://github.com/althonos/pylinearcapr/stargazers

`Cython <https://cython.org/>`_ *bindings and Python interface to* `LinearCapR <https://github.com/hoget157/LinearCapR>`_,
*a fast method to compute structural-context probabilities for RNA nucleotides.*

|Actions| |Coverage| |PyPI| |Bioconda| |AUR| |Wheel| |Versions| |Implementations| |License| |Source| |Mirror| |Issues| |Docs| |Changelog| |Downloads|

.. |Actions| image:: https://img.shields.io/github/actions/workflow/status/althonos/pylinearcapr/test.yml?branch=main&logo=github&style=flat-square&maxAge=300
   :target: https://github.com/althonos/pylinearcapr/actions

.. |Coverage| image:: https://img.shields.io/codecov/c/gh/althonos/pylinearcapr/branch/main.svg?style=flat-square&maxAge=600
   :target: https://codecov.io/gh/althonos/pylinearcapr/

.. |PyPI| image:: https://img.shields.io/pypi/v/pylinearcapr.svg?style=flat-square&maxAge=3600
   :target: https://pypi.python.org/pypi/pylinearcapr

.. |Bioconda| image:: https://img.shields.io/conda/vn/bioconda/pylinearcapr?style=flat-square&maxAge=3600
   :target: https://anaconda.org/bioconda/pylinearcapr

.. |AUR| image:: https://img.shields.io/aur/version/python-pylinearcapr?logo=archlinux&style=flat-square&maxAge=3600
   :target: https://aur.archlinux.org/packages/python-pylinearcapr

.. |Wheel| image:: https://img.shields.io/pypi/wheel/pylinearcapr?style=flat-square&maxAge=3600
   :target: https://pypi.org/project/pylinearcapr/#files

.. |Versions| image:: https://img.shields.io/pypi/pyversions/pylinearcapr.svg?style=flat-square&maxAge=3600
   :target: https://pypi.org/project/pylinearcapr/#files

.. |Implementations| image:: https://img.shields.io/pypi/implementation/pylinearcapr.svg?style=flat-square&maxAge=3600&label=impl
   :target: https://pypi.org/project/pylinearcapr/#files

.. |License| image:: https://img.shields.io/badge/license-GPLv3-blue.svg?style=flat-square&maxAge=2678400
   :target: https://choosealicense.com/licenses/gpl-3.0/

.. |Source| image:: https://img.shields.io/badge/source-GitHub-303030.svg?maxAge=2678400&style=flat-square
   :target: https://github.com/althonos/pylinearcapr/

.. |Mirror| image:: https://img.shields.io/badge/mirror-EMBL-009f4d?style=flat-square&maxAge=2678400
   :target: https://git.embl.de/larralde/pylinearcapr/

.. |Issues| image:: https://img.shields.io/github/issues/althonos/pylinearcapr.svg?style=flat-square&maxAge=600
   :target: https://github.com/althonos/pylinearcapr/issues

.. |Docs| image:: https://img.shields.io/readthedocs/pylinearcapr?style=flat-square&maxAge=3600
   :target: http://pylinearcapr.readthedocs.io/en/stable/?badge=stable

.. |Changelog| image:: https://img.shields.io/badge/keep%20a-changelog-8A0707.svg?maxAge=2678400&style=flat-square
   :target: https://github.com/althonos/pylinearcapr/blob/main/CHANGELOG.md

.. |Downloads| image:: https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fpepy.tech%2Fprojects%2Fpylinearcapr&search=%5B0-9%5D%2B.%5B0-9%5D%2B(k%7CM)&style=flat-square&label=downloads&color=303f9f&cacheSeconds=86400
   :target: https://pepy.tech/project/pylinearcapr



Overview
--------

`LinearCapR <https://github.com/hoget157/LinearCapR>`_ is a fast method by
Otagaki _et al._ for linear-time computation of per-nucleotide 
structural-context probabilities of RNA. The algorithm builds on the stochastic
context-free grammar method CapR by implementing beam-searched-based
linearization to maintain a linear time complexity without imposing a base-pair
span limit which would discard long-range base-pairing interactions.

``pylinearcapr`` is a Python module that provides bindings to LinearCapR 
``v1.0`` using `Cython <https://cython.org/>`_. It implements a user-friendly, 
Pythonic sinterface to profile sequences and output probability arrays, which 
has the following advantage:


.. grid:: 1 2 3 3
   :gutter: 1

   .. grid-item-card:: :fas:`battery-full` Batteries-included

      Just add ``pylinearcapr`` as a ``pip`` or ``conda`` dependency, no need
      for the FAMSA binary or any external dependency.

   .. grid-item-card:: :fas:`screwdriver-wrench` Flexible

      Create a `~pylinearcapr.StructuralProfiler` and feed it sequences
      as Python strings without needing any I/O.

   .. grid-item-card:: :fas:`gears` Practical

      Retrieve output probabilities in a dense matrix which can be used
      transparently with `NumPy <https://numpy.org>`_.

   .. grid-item-card:: :fas:`server` Parallel

      Run computations in parallel using the thread-safe interface.

   .. grid-item-card:: :fas:`check` Consistent

      Get the same results as the latest LinearCapR version (``v1.0.4``).

   .. grid-item-card:: :fas:`toolbox` Feature-complete

      Access all the features of the original CLI through the 
      :doc:`Python API <api/index>`.



Setup
-----

Run ``pip install pylinearcapr`` in a shell to download the latest release and all
its dependencies from PyPi, or have a look at the
:doc:`Installation page <guide/install>` to find other ways to install 
``pylinearcapr``.


Library
-------

.. toctree::
   :maxdepth: 2

   User Guide <guide/index>
   API Reference <api/index>


Related Projects
----------------

The following Python libraries may be of interest for bioinformaticians.

.. include:: related.rst


License
-------

This library is provided under the `MIT License <https://choosealicense.com/licenses/mit/>`_.

LinearCapR is developed by `Takumi Otagaki <https://github.com/TakumiOtagaki>`_
and is distributed under the terms of the MIT license as well.

*This project is in no way not affiliated, sponsored, or otherwise endorsed by
the original LinearCapR authors. It was developed by* `Martin Larralde <https://github.com/althonos>`_ *during his
post-doctoral project at the* `Idiap Research Institute <https://idiap.ch/en/>`_
*in the* `Human-Centered Health AI <https://idiap.ch/en/research/groups/human-centered-health-ai>`_ 
group.
