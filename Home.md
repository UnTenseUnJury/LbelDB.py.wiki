# LbelDB.py

[![PyPI version](https://badge.fury.io/py/LbelDB.svg)](https://badge.fury.io/py/LbelDB)
[![License: Unlicense](https://img.shields.io/badge/license-Unlicense-green.svg)](http://unlicense.org/)

Welcome to the LbelDB.py documentation!

This is the Home page, where you can see how to install the package, an example on how to use it, information about contributing to its development and the license it is released under.

## Installation

```sh
$ pip install LbelDB
```

## Usage

```py
import ldb

ldb.init() # general initialization

ldb.create(("name","score")) # creates the dbs first labels or columns

for i in enumerate(scores):
    ldb.update_ri(i[0] , 1 , i[1]) # updates the scores in each row

ldb.store() # stores to the db to the `.lbel` file

ldb.retrieve() # retrieves the db from memory 

ldb.view() # prints the db to the console
```

## Contributing

Pull requests are welcome. For major changes, open an issue first to discuss what you would like to change.

Please make sure to update tests appropriately.

## License

Released under the [Unlicense](https://choosealicense.com/licenses/unlicense/) license.
