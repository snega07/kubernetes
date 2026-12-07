emptydir volume
static and dynamic provisioning of volume 
kill container process kill 9 pid, pod restart policy will create the container-> the data will stay if pod itself get restarted data will be gone.

Storage Admin -> PV rwmode
User -> Service owner creates PVC -> I need 10gb of memory -> PVC get matched with PV PV-PVC binding

Mode: 
rw once
read only many
rw many
rwoncepod

backend: 

hostpath

reclaim policy - retain, delete, recycle

Storage class:

The storage must not reside on host. It must reside on NAS or cloud. We get the storage from other thirs party vendor.

Storage class(Specify provisioner(NAS, AWS, Azure, GCP)) -> PV -> PVC