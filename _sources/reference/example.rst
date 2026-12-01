.. _python_example:

Example usage (Python API)
==========================
A typical use of the cryodecoder Python API is to parse data from a set of blocks from CHIL dataloggers and instruments. This example takes a set of CHIL datalogger blocks that were transmitted over the satellite link, parses them and prints out the record of temperature data.

To start with, we need to import the `cryodecoder` module (and submodules). We also use the `datetime` module in this example, so import we import that too.
Noramlly we would load the data from an external source such as a file or download it from Cloudloop (see :py:func:`get_message_from_cloudloop <cryodecoder.cloudloop.get_message_from_cloudloop>`). For simplicity, in this example we load the data as a hexadecimal string directly into the program.

.. code-block:: Python

    import cryodecoder, cryodecoder.parser, cryodecoder.blocks
    # Other libraries
    import datetime

    data = "447100315349544058056b005226450c454c6d449c9c31c100000000560e2b7200000000880eb031f00aa831420640038007003e4d3e0244244810a026cf0107ab43072ff90f450f7cff410c50fef9fcc6fe55fe3d423efd4b0d8583fe3e03458200000000c842540a37002200e6031f001300a8446500315349545556056b005226450c174e6d4476a232c100000000560e127200000000f019a031581690314206c0038007c03e4d3201442448320026ce0107ab430791c00f720ffbff410c5eff8effcd02fe0d0003a2c24b0da043023e00ed7100000000c80096447100315349542e56056b005226450c88516d4471b132c100000000560e2e7200000000380eb831f00ab03142068003800840404d3e01442448130026cf0107ab43072d2810710f43ff410c5ffecafd1501fe2fb4277fe74b0dbf46013c00ed7100000000c842540ae800830373018600810082"

Now that we have imported the `cryodecoder` module and loaded in some data, we can parse it using the :py:class:`Parser <cryodecoder.parser.Parser>` object. To do this, we create an instance of the parser, convert our hexadecimal data to bytes and send this to it. Once the parser has the data, we then process it until the parser has finished.

.. code-block:: Python

    # Setup a parser object
    parser = cryodecoder.parser.Parser()

    # Assign the data to it
    parser.push(bytes.fromhex(data))

    # And parse it until complete
    while not parser.complete():
        parser.update()

We can check whether the Parser has found any data using the :py:meth:`available() <cryodecoder.parser.Parser.available>` method, which will return the number of blocks currently stored in the buffer. We can then use the :py:meth:`read() <cryodecoder.parser.Parser.read>` method to store these blocks locally.

.. code-block:: Python
    
    # Make a list of blocks
    blocks = []
    while parser.available():
        # Read each available block (and the time it was parsed)
        timestamp_at_parsing, block = parser.read()
        # Because we're parsing all the blocks at once, we discard the tiemstamp
        blocks.append(block)

Doing this every time we want to read data from a hexadecimal string could become a bit tiresome, so there is a handy :py:func:`parse_hex() <cryodecoder.parse_hex>` method which achieve the same outcome as the above

.. code-block:: Python

    blocks_alternative = cryodecoder.parse_hex(data)
    # Check that the data is the same
    assert blocks_alternative == blocks

Now that we have loaded our data into a local variable `blocks`, we can start to process it. In this example, we are aiming to get the time the data was received, which instrument ID it was received from and the temperature recorded by that instrument.

For simplicity in this example, we are going to assume that we are only dealing with :py:class:`Block_D_Datalogger <cryodecoder.blocks.Block_D_Datalogger>` blocks. In reality, there may be other block types that need to be considered (such as :py:class:`Block_R_Receiver <cryodecoder.blocks.Block_R_Receiver>`).

To give the example a bit of structure and separate out our code, we are going to write a function `get_time_id_temp()` which strips the time, instrument ID and temperature from a `Block_D_Datalogger` block. The purpose of the function is to find and strip the relevant data from different levels. The function defintion is split across multiple blocks below as we build the function up and explain different sections. We start by checking that we are dealing with the type of block that we expect:

.. code-block:: Python

    def get_time_id_temp(block : cryodecoder.blocks.Block_D_Datalogger):

        # Check we have the right type of block
        if not isinstance(block, cryodecoder.blocks.Block_D_Datalogger):
            raise TypeError("Not a Block_D_Datalogger block!")

        # Temporary variables to store the fields we are looking for
        time = None; id = None; temperature = None

Once we've checked that we have the right type of block, we can try and find the timestamp at which the data was received which should be a member of the `Block_D_Datalogger` class. We then convert the 32-bit integer to a datetime object for convenience.

.. code-block:: Python
    
        # The timestamp is contained in the top level of the datalogger block and
        # is stored as a 32-bit integer (seconds since Unix epoch 1970-01-01 
        # 00:00:00)
        time_raw = block.timestamp.value
        # Convert the time to a datetime object with a UTC timestamp
        time = datetime.datetime.fromtimestamp(time_raw, tz=datetime.UTC)

The next piece of the puzzle is to get the instrument ID. This is actually stored in the MBus modem used by CHIL instruments and so we need to check whether we have an MBus packet within our `Block_D_Datalogger` object.

.. code-block:: Python

        # The instrument ID is contained within the MBus block (M) which is a
        # child of the datalogger block.
        mbus_block = block.getChild(cryodecoder.blocks.Block_M_MBusPacket)

The `getChild()` method is useful to find a specific nested block (there should only be one child of each type). If no child is found, the method returns `None`.

.. code-block:: Python

        # As good practice, we deal with the case where no MBus is available by 
        # raising an exception.
        if mbus_block is None:
            raise ValueError("No MBus block in data!")

        # Get the instrument ID from the block
        id_raw = mbus_block.uid.value
        # and convert it to an eight-character hexadecimal string
        id = f"{id_raw:08x}"

Now that we have got the ID, we can find the temperature. This is stored within a :py:class:`Block_C_CHIL <cryodecoder.blocks.Block_C_CHIL>` block, which we can expect to find within the MBus packet. We use the `getChild()` method again to look for this and retrieve the temperature data

.. code-block:: Python

        # Finally, we need to find the temperature. This should be within a CHIL 
        # block within the MBus block.
        chil_block = mbus_block.getChild(cryodecoder.blocks.Block_C_CHIL)

        # Again, we'll check that it exists...
        if chil_block is None:
            raise ValueError("No CHIL block in data!")

        # Then we can strip the temperature value
        temperature = chil_block.temperature_tmp117.convertedValue

        # Finish up the funcion by return the values we found
        return time, id, temperature

A complete listing of the `get_time_id_temp()` function can be found at the bottom of the page.

We can use the function we have just created to get the data from each block that we loaded earlier. This is done fairly trivially by looping over each block and storing the returned values.

.. code-block:: Python

    # Iterate over each block, keeping track of the order with enumerate
    for index, block in enumerate(blocks):
        try: # catch any errors with the block if data isn't available
            time, id, temp = get_time_id_temp(block)
            # Store data in our array
            ids.append(id)
            timestamps.append(time)
            temperatures.append(temp)
        except TypeError:
            print(f"Not a Block_D_Datalogger block!")
        except ValueError:
            print(f"Missing data in block #{index}")

Finally, we can print out the data we have collected.

.. code-block:: Python

    # Print out the data 
    for time, id, temp in zip(timestamps, ids, temperatures):
        print(time, id, temp)

If everything has worked successfully, you should see the following output

.. code-block::

    2026-11-24 09:26:24+00:00 cf26a010 -1.03125
    2026-11-24 09:18:13+00:00 ce260032 -0.0390625
    2026-11-24 09:17:34+00:00 cf260013 -1.4765625

Congratulations! For more information, refer to the :ref:`full API <api_reference>`. Happy cryodecoding...

Code listing
----------------------------------
Complete listing of the example above (with valid indentation) for easier copy-and-pasting!

.. code-block:: Python
            
    import cryodecoder, cryodecoder.parser, cryodecoder.blocks
    # Other libraries
    import datetime

    # Load in a set of example data (this is made up of multiple blocks).
    data = "447100315349544058056b005226450c454c6d449c9c31c100000000560e2b7200000000880eb031f00aa831420640038007003e4d3e0244244810a026cf0107ab43072ff90f450f7cff410c50fef9fcc6fe55fe3d423efd4b0d8583fe3e03458200000000c842540a37002200e6031f001300a8446500315349545556056b005226450c174e6d4476a232c100000000560e127200000000f019a031581690314206c0038007c03e4d3201442448320026ce0107ab430791c00f720ffbff410c5eff8effcd02fe0d0003a2c24b0da043023e00ed7100000000c80096447100315349542e56056b005226450c88516d4471b132c100000000560e2e7200000000380eb831f00ab03142068003800840404d3e01442448130026cf0107ab43072d2810710f43ff410c5ffecafd1501fe2fb4277fe74b0dbf46013c00ed7100000000c842540ae800830373018600810082"

    # Setup a parser object
    parser = cryodecoder.parser.Parser()

    # Assign the data to it
    parser.push(bytes.fromhex(data))

    # And parse it until complete
    while not parser.complete():
        parser.update()

    # Make a list of blocks
    blocks = []
    while parser.available():
        # Read each available block (and the time it was parsed)
        timestamp_at_parsing, block = parser.read()
        # Because we're parsing all the blocks at once, we discard the tiemstamp
        blocks.append(block)

    # We would achieve the same thing in this instance by using parse_hex()
    blocks_alternative = cryodecoder.parse_hex(data)

    # Check that these are the same by using an assert statement
    assert blocks == blocks_alternative

    # We don't know what type of data we have in the blocks we have loaded.
    # We're interested in temperature data so will loop through the blocks
    # and try to find the TMP117 data contained in the CHIL (C) block.

    # We'll assume that we are dealing with datalogger (D) blocks and not 
    # worry about legacy packet types for now. To begin, we write a function
    # that takes datalogger blocks and gets the three fields we are interested in.
    def get_time_id_temp(block : cryodecoder.blocks.Block_D_Datalogger):

        # Check we have the right type of block
        if not isinstance(block, cryodecoder.blocks.Block_D_Datalogger):
            raise TypeError("Not a Block_D_Datalogger block!")

        # Temporary variables to store the fields we are looking for
        time = None; id = None; temperature = None
        
        # The timestamp is contained in the top level of the datalogger block and
        # is stored as a 32-bit integer (seconds since Unix epoch 1970-01-01 
        # 00:00:00)
        time_raw = block.timestamp.value
        # Convert the time to a datetime object with a UTC timestamp
        time = datetime.datetime.fromtimestamp(time_raw, tz=datetime.UTC)

        # The instrument ID is contained within the MBus block (M) which is a
        # child of the datalogger block.
        mbus_block = block.getChild(cryodecoder.blocks.Block_M_MBusPacket)

        # As good practice, we deal with the case where no MBus is available by 
        # raising an exception.
        if mbus_block is None:
            raise ValueError("No MBus block in data!")

        # Get the instrument ID from the block
        id_raw = mbus_block.uid.value
        # and convert it to an eight-character hexadecimal string
        id = f"{id_raw:08x}"

        # Finally, we need to find the temperature. This should be within a CHIL 
        # block within the MBus block.
        chil_block = mbus_block.getChild(cryodecoder.blocks.Block_C_CHIL)

        # Again, we'll check that it exists...
        if chil_block is None:
            raise ValueError("No CHIL block in data!")

        # Then we can strip the temperature value
        temperature = chil_block.temperature_tmp117.convertedValue

        # Return the values
        return time, id, temperature

    # Before applying our new function to each block, we create empty lists to
    # store the instrument ID, timestamp and temperature
    ids = []; timestamps = []; temperatures = []

    # Iterate over each block, keeping track of the order with enumerate
    for index, block in enumerate(blocks):
        try: # catch any errors with the block if data isn't available
            time, id, temp = get_time_id_temp(block)
            # Store data in our array
            ids.append(id)
            timestamps.append(time)
            temperatures.append(temp)
        except TypeError:
            print(f"Not a Block_D_Datalogger block!")
        except ValueError:
            print(f"Missing data in block #{index}")

    # Print out the data 
    for time, id, temp in zip(timestamps, ids, temperatures):
        print(time, id, temp)