# PLWP

### `Nimbus\Content\Blueprint\Weapon\Player`

### 4AGM (AGM-65D [IR] / Kh-29T [TV])
```
DAMAGE
Damage                                        60 -> 120
ImpactRadius                                     -> 250
MaxLoadedCount                                 4 -> 12

MOBILITY
LifeTime                                       9 -> 30
LoadTime                                      10 -> 6

LOCKON
LockonAngle                                 27,5 -> 25
LockonRange                                35000 -> 120000
TargetSelectionMidRange                    10000 -> 150000
LockonInitialSpeed                           240 -> 320
LockonAccelerationTime                      2,75 -> 1
LockonDelayBetweenSeekers                   0,2 -> 0,1

HOMING
AltitudeAboveTarget                          700 -> 1000
```

### 8AGM (AGM-179 [AR])
```
DAMAGE
Damage                                        60 -> 120
ImpactRadius                                     -> 250
MaxLoadedCount                                 8 -> 24

MOBILITY
LifeTime                                       9 -> 30
LoadTime                                      15 -> 10

LOCKON
LockonAngle                                 32,5 -> 30
LockonRange                                40000 -> 80000
LockonInitialSpeed                           240 -> 320
LockonMaximumSpeed                           640 -> 960
LockonAccelerationTime                      2,75 -> 1
LockonDelayBetweenSeekers                   0,15 -> 0,1

HOMING
AltitudeAboveTarget                          700 -> 1000
```

### GPB (GBU-24 / KAB-500L / BGL-1000 [LG])
```
DAMAGE
Damage                                                 120 -> 600
ImpactRadius                                           600 -> 740
bIsAntiShip                                                -> True
MaxLoadedCount                                           2 -> 6

MOBILITY
InitialSpeed                                      277,7778 -> 0
LoadTime                                                15 -> 10
SpawnAngleLimit                                         60 -> 100

LOCKON
LockonAngle                                           22,5 -> 12,5
LockonRange                                          25000 -> 50000
SelectionAssistAngle                                     0 -> 10
SelectionAssistRange                                     0 -> 50000
SelectionAssistType                                        -> SEMI_ACTIVE

HOMING
HomingType                                                 -> SEMI_ACTIVE

COLLISION
OnCollisionParticles                       FX_Concrete_L01 -> FX_GroundImpact_mop
OnCollisionParticlesDestroyedTarget                        -> FX_GroundImpact_mop
OnConcreteCollisionParticle                FX_Concrete_L01 -> FX_B_Buster_Explosion_Miss00
OnGlassCollisionParticle                   FX_Concrete_L01 -> FX_B_Buster_Explosion_Miss00
OnGroundCollisionParticle                    FX_Ground_L01 -> FX_B_Buster_Explosion_Miss00
OnIceCollisionParticle                      FX_Iceberg_L01 -> FX_B_Buster_Explosion_Miss00
```

### FAEB (BLU-96)
```
DAMAGE
Damage                                                  67 -> 800
ImpactRadius                                          2850 -> 5000
HeightToExplodeMeter                                    50 -> 250
DamageDelaySpreadSpeed                                 450 -> 1000
MaxLoadedCount                                             -> 8

MOBILITY
InitialSpeed                                      1388,889 -> 0
LoadTime                                              10,5 -> 12
SpawnAngleLimit                                         60 -> 100

COLLISION
OnCollisionParticles                               FX_FAEB -> FX_ms17supsExplosion01
OnConcreteCollisionParticle                        FX_FAEB -> FX_ms17supsExplosion01
OnGlassCollisionParticle                           FX_FAEB -> FX_ms17supsExplosion01
OnGroundCollisionParticle                          FX_FAEB -> FX_ms17supsExplosion01
OnIceCollisionParticle                             FX_FAEB -> FX_ms17supsExplosion01
OnSeaCollisionParticle                             FX_FAEB -> FX_ms17supsExplosion01

SOUND
SpecializedCollisionSound                    ExplosionFAEB -> IRBMExplosion

CAMERA
PlayCameraShakeImpactResponse_Type              BombImpact -> HeliosBombImpactTask
```