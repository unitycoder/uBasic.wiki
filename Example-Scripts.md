### 3D Projection

<img width="351" height="380" alt="image" src="https://github.com/user-attachments/assets/9038ed83-56d7-42f4-90ca-83bcf18c13e4" />

```basic
SCREEN 320,200
CLS 0

' CAMERA
DIM CX,CY,CZ:CX=0:CY=0:CZ=-3
DIM SHARED FOV : FOV = 80
DIM CAMSPEED : CAMSPEED = 0.2

' POINTS
CONST COUNT = 125

DIM PX(COUNT),PY(COUNT),PZ(COUNT)

' INIT POINTS
DIM N%:N%=0
DIM S: S = 1/2

FOR X = -1 TO 1 STEP S
    FOR Y = -1 TO 1 STEP S
        FOR Z = -1 TO 1 STEP S
            PX(N) = X
            PY(N) = Y
            PZ(N) = Z
            N=N+1
        NEXT Z
    NEXT Y
NEXT X

' ...rest of your code...

FUNCTION PROJECT_X(X,Z)
    PROJECT_X = (FOV * X / Z) + SCRW/2
END FUNCTION

FUNCTION PROJECT_Y(Y,Z)
    PROJECT_Y = SCRH/2 - (FOV * Y / Z)
END FUNCTION
```

### Next example