# clustering of subfunctions

![](https://github.com/f-division-2019-2020-odd/Repo-15/blob/master/11111111111111111.png?raw=true)

## identified list of subsystem
### 1.Input unit.
### 2.Crushing unit.
### 3.Dispensing and storing unit.
### 4.Indication unit.

# SYSTEM INTERACTIONS DETAILS TABLE
## Interaction details:
### Material interactions: Solids, Liquids and gases that flow from one subsystem to next.

### Energy interactions: Energies that must be transmitted or shielded between subsystems.

### Data interactions: Signals (tactile, acoustic, electrical, visual, etc.) that must be processed from one sub system to the next.

### Spatial interactions: Geometrical dimensions, degrees of freedom, tolerances and constraints that must be maintained between the subsystems.

1.INPUT UNIT

|--|CRUSHING UNIT|DISPENSING AND STORING UNIT|INDICATION UNIT|
|--|--|--|--|
|ENERGY|yes|no|no|
|MATERIAL|yes|yes|no|
|DATA|no|no|yes|
|SPATIAL|yes|yes|no|

2.CRUSHING UNIT

|--|INPUT UNIT|DISPENSING AND STORING UNIT|INDICATION UNIT|
|--|--|--|--|
|ENERGY|yes|yes|no|
|MATERIAL|yes|yes|no|
|DATA|no|no|yes|
|SPATIAL|yes|yes|no|

3.DISPENSING AND STORING UNIT

|--|INPUT UNIT|CRUSHING UNIT|INDICATION UNIT|
|--|--|--|--|
|ENERGY|no|yes|no|
|MATERIAL|yes|yes|no|
|DATA|no|no|yes|
|SPATIAL|yes|yes|no|

4.INDICATION UNIT

|--|INPUT UNIT|DISPENSING AND STORING UNIT|CRUSHING UNIT|
|--|--|--|--|
|ENERGY|no|no|no|
|MATERIAL|no|no|no|
|DATA|yes|yes|yes|
|SPATIAL|no|no|no|
