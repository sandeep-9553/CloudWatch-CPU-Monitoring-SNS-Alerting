
# Install stress-ng
sudo dnf install -y stress-ng

# Check CPU processors
nproc

# Check CPU utilization
top

# Generate CPU load for 180 seconds
stress-ng --cpu $(nproc) --timeout 180s &

# Check stress-ng process
pgrep -a stress-ng

# Check running processes
ps aux | grep stress-ng
