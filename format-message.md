`format-message` is a small PHP program that formats a single N2K datagram or message such that it can be sent through [[actisense-serial]] to your N2K bus.

### Why PHP?

This code will be reused once we will extend canboat to include a website. PHP will be the language on the server site, as it is understandable and very easy to integrate into HTML pages.

### Use

At the moment the database supplied with the program is only capable of generating one PGN. Generating your own PGNs can be done by adding to the database, but we hope to convert the main PGN database to a different format that allows us to generate a full database for this program as well. Please join in if you need this!

### So what is that single PGN that it can generate?
At the moment the database is:

    { "request_pgn": 
      { "args": "pgn"
      , "pgn" :  59904
      , "data": "pack('VX',$pgn)"
      }
    }

In other words it only allows you to send a request to one or all devices on the bus with the request that the device(s) send a particular PGN onto the bus.

A very useful variation of this is for a request for PGN 126996, which is the "Product Information" that all devices must be able to transmit. Once you send out this:

    format-message 255 request_pgn 126996

and send it to [[actisense-serial]] directly, or write it into a pipeline that has the gateway open (see [[Using]] for the fifo and socket recipes), you will know the name and type of all devices on your bus.

