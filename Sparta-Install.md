
```
EpMonitor current disable.
[ 
  Metacello new
    baseline: 'Sparta';
    repository: 'github://kenjirofukuda/sparta:pharo6.1/src';
    load: #development
] ensure: [ EpMonitor current enable ]
```