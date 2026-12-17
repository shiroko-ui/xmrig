sudo apt install git build-essential cmake libuv1-sev libaal-dev libhw-dev libhwloc-dev -y
cd xmrig
mkdir build 
cd build
cmake ..
make -j$(nproc)
