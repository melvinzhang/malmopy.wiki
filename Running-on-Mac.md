1. Downlolad and unzip https://github.com/melvinzhang/ai-python-course/archive/master.zip It will create a folder named `ai-python-course-master`

2. Download and unzip https://github.com/Microsoft/malmo/releases/download/0.30.0/Malmo-0.30.0-Mac-64bit_withBoost.zip It will create a folder named `Malmo-0.30.0-Mac-64bit_withBoost`

3. Download malmo repo and checkout 0.30.0 and build MalmoPython.so from source. See docs/build_macosx.md for details.
```
cp malmo/Malmo/src/PythonWrapper/MalmoPython.so ai-python-course-master/src/
```

4. Open a terminal and start Malmo
```
cd Malmo-0.30.0-Mac-64bit_withBoost/Minecraft
./launchClient.sh
```

5. Open a terminal, and start Python example
```
cd ai-python-course-master
python3 src/cliff_walking.py
```

