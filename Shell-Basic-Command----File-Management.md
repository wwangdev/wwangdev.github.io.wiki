#Shell Basic Command -- File Management

---

## Need to know

* Linux use '/' instead of '\' to for directories.
* Linux File System Hierarchy: "man hier" for more details
	* /bin
	* /boot
	* /dev
	* /etc
	* /home
	* /lib
	* /lib64
	* /mnt
	* /opt
	* /proc
	* /root
	* /sbin
	* /tmp
	* /usr
	* /var
	* /lost+found
	
* **Mode bits**: owner(u), group(g), and others(o); each has three bits -- read(r), write(w), and execute(x).
* For folders: x -- entrance, r -- list files, w -- rm/mv/touch files. 
* File Types:
	* -: regular file
	* d: directory
	* b: block file
	* c: character device file
	* p: named pipe file or just a pipe file
	* l: symbolic link file
	* s: socket file
	


## Share Files

### Make group example
* $ **sudo groupadd workgroup** _add a group named workgroup_
* $ **sudo useradd -G workgroup xxl** _add user xxl to workgroup_
* $ **sudo passwd xxl** _set password for xxl_
* $ **sudo mkdir work** _makedir with owner/group root_
* $ **sudo chgrp workgroup work** _change group of work to workgroup_
* $ **sudo chmod g+rwx work** _add group mod of work of rwx_
* $ **sudo chmod o-rwx work** _remove other mod of work of rwx_
* $ **sudo chown ww work** _change owner of work to ww_
* $ **touch test** _make a file_
* $ **su xxl** _switch to user: xxl_
* $ **rm test** _delete file test_

If want to add an existing user to a group, use:

**sudo usermod -a -G workgroup xxl**: -a:append.

## Directory and File Manipulation

### New
* **mkdir**: make directory. -p: make parents directory if needed.
* **touch**: make empty file or modify the establish time and date of a file.

### Move
* **mv**: move. -i: prompt when overwrite, -b: add "~" to old files when conflict.
* **mv**: rename.

### Copy
* **cp**: copy. -i: prompt when overwrite, -b: add "~" to old files when conflict, -r: recursive, with folder.

### Remove
* **rmdir**: remove a directory
* **rm**: remove file/directory. -i: prompt, -f: no prompt even with read-only file, -r: recursive.

### Change owner and group
* **chown**: sudo chown xxl:workgroup work _change work's owner to xxl and workgroup to workgroup_.
* chown :nogroup _keep owner and change group to nogroup_
* chown -R: recursive.
* **chgrp**: chgrp XXX is the same as chown :XXX.

### Change mode
* **chmod**: chmod [ugoa][+-=][rwx]. 
* chmod o=u XXX _mod other as user mode bits_
* Only owner and root can modify mode bits.
* chmod 751 XXX _rwxr-x--x_

### Link
* **ln**: ln-s Target Link_name _link a Link_name to Target_
* ln -s: soft link; no "-s": hard link. Use -s!

### Redirect
* **>**: write to.
* **>>**: append to.
* **<<**: << XX : read until XX.

### Pipe
* **|**: ls | grep ay _ls result as input of grep ay_