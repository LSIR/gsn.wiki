GSN has two attributes for supporting continuous queries. These attributes are only available in _source_ elements. These attributes support both time and count based values. Time-based values are consisting of integers immediately followed by _s_, _m_, _h_ for seconds, minute and hour respectively. Count-based value is a single integer number. In order to understand how these two attributes work, please refer to [book of GSN](https://github.com/LSIR/gsn/blob/documentations/book-of-gsn/main.pdf?raw=true).

 * "slide" specifies the sliding value. 
 * "storage-size" specifies the window size.

Example, window-size of 10 and sliding value of 1 minute.

`
<source alias="source1" sampling-rate="1" storage-size="10" slide="1m" >
`