In a Glance
-----------
Reading and writing data from/to the disk is implemented by the readers and writers. They are defined as derived classes of `mincepie.mapreducer.BasicReader` and `mincepie.mapreducer.BasicWriter` respectively. You can either use the predefined readers and writers for simple tasks, or write your own reader and writer classes that fit your input data.

Readers
-------
A reader implements the `read()` method, which takes a string as the input (provided by commandline argument `--input`) and produces a dictionary of key value pairs that are then fed into the mapper.

The default reader, `BasicReader`, assumes that the input is a string specifying a certain file pattern, uses glob to retrieve a list of files, and emits the resulting filenames as the values, and a simple sorted index as the keys. For example, if your input is `--input=/temp/*.txt` where the folder `temp` contains three txt files, `apple.txt`, `bee.txt`, `corgi.txt`, then the reader returns

    {0: 'apple.txt', 1: 'bee.txt', 2: 'corgi.txt'}

Another predefined reader, `FileReader`, takes a similar input, but emits each line of each file as the value, with the corresponding `filename:linenumber` as the corresponding key.

A third predefined reader, `IterateReader`, takes an integer value as the input, and emits `(i,i)` key value pairs for i in `range(n)`. Foe example, if your input is `--input=5`, the reader returns

    {0: 0, 1: 1, 2: 2, 3: 3, 4: 4}

Writers
-------
A reader implements the `read()` method, which takes the dictionary of key value pairs, and either prints them or stores them to disk.

The default writer, `BasicWriter`, prints the dictionary to screen using the format

    repr(key), ':', repr(value)

Another writer, `FileWriter`, writes the output to a file specified by `--output` instead of printing to screen.

Another predefined writer, `PickleWriter`, simply dumps the dictionary to file using `cPickle`.


Register your Reader and Writer
-------------------------------
Similar to the mapper and reducer registering, you can register your reader and writer using `mincepie.mapreducer.REGISTER_READER` and `mincepie.mapreducer.REGISTER_WRITER`. 
