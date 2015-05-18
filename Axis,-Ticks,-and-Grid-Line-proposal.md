_This is currently just a proposal._

# c3-[x,y]-axis
```
<c3-chart>
  <c3-[x,y]-axis
    type='(timeseries)'
    label=''
  />
</c3-chart>
```

Additional params we could support:
* just about everything here, down http://c3js.org/reference.html#axis-x-show

## c3-tick
```
<c3-chart>
  <c3-[x,y]-axis
    <c3-tick
      format='' // http://c3js.org/reference.html#axis-x-tick-format
      no-fit // http://c3js.org/reference.html#axis-x-tick-fit
      values='[]' // e.g. timeseries values - http://c3js.org/samples/timeseries.html
    />
  </c3-[x,y]-axis>
</c3-chart>
```

Additional params we could support:
* just about everything here, down: http://c3js.org/reference.html#axis-x-tick-centered

# c3-[x,y]-grid-line
```
<c3-chart>
  <c3-[x,y]-grid-line
    value=''
    text=''
    position=''
    class=''
  />
</c3-chart>
```

Reference: http://c3js.org/reference.html#grid-x-show.