## Regarding data output formats

Currently, all data coming in to AmigoProxy has the Moovbox format, which is an XML object like the following example:

    <gps id="4">
      <coordinates>
        <coordinate>
          <fix>0</fix>
          <time>1500392468</time>
          <latitude>-122.432320491</latitude>
          <longitude>37.7654641666</longitude>
          <altitude>0</altitude>
          <climb>0</climb>
          <speed>0</speed>
          <separation>0</separation>
          <track>0</track>
          <satellites>0</satellites>
        </coordinate>
      </coordinates>
    </gps>

If you choose to have AmigoProxy forward XML to your target, this is the format the data will have when POSTing to your endpoint.

As you may have noticed, the latitude and longitude values in this object are switched. Moovbox returns these two values swapped, so we've added an extra configuration option when defining a Target in AmigoProxy. This "Reverse" option switches the lat and lng values in the AmigoProxy server before forwarding them to the targets. If you wish to do this yourself or have code that already does this, AmigoProxy can forward the Moovbox data as is.

We've also added an option to forward the data in JSON format. If you choose this option, this is an example of the data that will be forwarded to your endpoint:

