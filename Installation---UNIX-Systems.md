## Set JAVA_HOME
```sh
    nano ~/.bashrc
```

At the end of the bashrc file add in
```sh
    export JAVA_HOME=/usr
    export PATH=$JAVA_HOME/bin:$PATH
```

## Run IMatrix
### Ubuntu/Debian/MAC OSX
```sh
    ### Type these commands consecutively
    git clone https://github.com/I-Matrix/IMatrix && cd IMatrix
    (cd src && rm -rf test) # Remove all tests for building/deploying purposes
    mvn clean install
    sudo mkdir /root/Downloads # For Cross Compatability with Windows
    (cd target && java -jar imatrix-0.0.1-SNAPSHOT.jar)
```
