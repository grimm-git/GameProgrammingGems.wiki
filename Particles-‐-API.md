# BOB Emitter API

## Emitter.init()
CONST MAX_EM = 5     'total number of parallel emitters

'return: Emitter handle or -1 for no emitter left
## Emitter.new(x!,y!,n%) as Integer
CONST MAX_BOB= 1000  'total number of BOBs

## Emitter.free(eh%)

## Emitter.setBOB(eh%,px%,py%,bobw%,bobh%,p%)

## Emitter.setPos(eh%, X!, Y!)

## Emitter.setTarget(eh%, X!, Y!, steps%)

## Emitter.setCallback(eh%, type%, cb$)
CONST CB_NEW    = 0  'called after BOB creation
CONST CB_UPDATE = 1  'called after BOB update
CONST CB_DONE   = 2  'called after all BOBs died or emitter reached target pos

## Emitter.setInterval(eh%, arg!)

## Emitter.on(eh%)

## Emitter.off(eh%)

## Emitter.respawn(eh%, flag%)

## Emitter.update(eh%)

## Emitter.draw(eh%)

