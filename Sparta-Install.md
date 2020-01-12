
```
EpMonitor current disable.
[ 
  Metacello new
    baseline: 'Sparta';
    repository: 'github://feenkcom/sparta:pharo6.1/src';
    load: #development
] ensure: [ EpMonitor current enable ]
```