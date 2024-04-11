After installing the [Prerequisites](https://github.com/polatory/polatory/wiki/Prerequisites), you can directly install the Python bindings:

```bash
pip install git+https://github.com/polatory/polatory.git
```

If you want to modify the code and test bindings, run `pip install .` inside the repository's root folder.

To verify the installation, run the following code within the Python interpreter:

```python
import polatory
import polatory.one
import polatory.two
import polatory.three
```