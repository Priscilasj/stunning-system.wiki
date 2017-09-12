# Install Java

Open Windows PowerShell and type:

    >java -version

If the messege is similar to this one:

java version "1.8.0_144"
Java(TM) SE Runtime Environment (build 1.8.0_144-b01)
Java HotSpot(TM) 64-Bit Server VM (build 25.144-b01, mixed mode)

To the next step. If Java is not installed, abort this testing!

Go to:

https://github.com/Priscilasj/stunning-system/releases

and download the latest release.

# Run

    java -cp sum-0.0.<RELEASE NUMBER>-SNAPSHOT.jar s2b.tst.sum.App

# Test Cases

## Test Cases

| Action | Expected |
| ---------- | ---------- |
Type '0'  in field A | |
Type '0' in field B | A= 0,000000 B= 0,000000 SUM=0,000000|

| Action | Expected |
| ---------- | ---------- |
Type '1'  in field A | |
Type '0' in field B | A= 1,000000 B= 0,000000 SUM=1,000000|