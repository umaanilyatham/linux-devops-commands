# 🚀 Linux Commands for DevOps (Complete Guide)

This README contains **100+ important Linux commands** with **definitions, explanations, and examples**. Perfect for DevOps interviews and real-time usage.

---

# 📁 1. File & Directory Commands

### pwd

**Definition:** Shows current working directory

```bash
pwd
```

### ls

**Definition:** Lists files and directories

```bash
ls
ls -l   # detailed list
ls -a   # hidden files
```

### cd

**Definition:** Change directory

```bash
cd /home
cd ..
```

### mkdir / rmdir

**Definition:** Create or remove directories

```bash
mkdir test
rmdir test
```

### rm

**Definition:** Remove files/directories

```bash
rm file.txt
rm -rf folder
```

### cp

**Definition:** Copy files/directories

```bash
cp file1 file2
cp -r dir1 dir2
```

### mv

**Definition:** Move or rename files

```bash
mv old.txt new.txt
```

---

# 📄 2. File Viewing & Editing

### cat

**Definition:** Display file content

```bash
cat file.txt
```

### less / more

**Definition:** View large files page by page

```bash
less file.txt
```

### head / tail

**Definition:** Show start or end of file

```bash
head file.txt
tail file.txt
tail -f logs.txt
```

### nano / vim

**Definition:** File editors

```bash
nano file.txt
vim file.txt
```

---

# 🔍 3. Search & Find

### find

**Definition:** Search files in directories

```bash
find . -name file.txt
```

### grep

**Definition:** Search text inside files

```bash
grep "error" file.txt
```

### locate

**Definition:** Quickly find files

```bash
locate file.txt
```

---

# 🔐 4. Permissions & Ownership

### chmod

**Definition:** Change file permissions

```bash
chmod 777 file.txt
chmod +x script.sh
```

### chown

**Definition:** Change ownership

```bash
chown user file.txt
```

---

# 📦 5. Package Management

### apt

**Definition:** Install/update packages

```bash
sudo apt update
sudo apt install nginx
```

---

# ⚙️ 6. Process Management

### ps

**Definition:** Show running processes

```bash
ps -ef
```

### top

**Definition:** Live process monitoring

```bash
top
```

### kill

**Definition:** Stop process

```bash
kill -9 PID
```

---

# 🌐 7. Networking Commands

### ip / ifconfig

**Definition:** Show IP address

```bash
ip a
```

### ping

**Definition:** Check connectivity

```bash
ping google.com
```

### curl / wget

**Definition:** Download data

```bash
curl http://example.com
wget file.zip
```

---

# 💾 8. Disk & Memory

### df

**Definition:** Disk usage

```bash
df -h
```

### du

**Definition:** Directory size

```bash
du -sh *
```

### free

**Definition:** Memory usage

```bash
free -m
```

---

# 👤 9. User Management

### adduser

**Definition:** Create user

```bash
adduser user1
```

### passwd

**Definition:** Set password

```bash
passwd user1
```

---

# 📦 10. Compression

### tar

**Definition:** Archive files

```bash
tar -cvf file.tar dir
```

### zip

**Definition:** Compress files

```bash
zip file.zip file.txt
```

---

# 🔄 11. File Transfer

### scp

**Definition:** Copy files remotely

```bash
scp file user@ip:/path
```

### rsync

**Definition:** Sync files efficiently

```bash
rsync -av source/ dest/
```

---

# 🐳 12. Docker Commands

### docker ps

**Definition:** List containers

```bash
docker ps
```

### docker run

**Definition:** Run container

```bash
docker run -d nginx
```

---

# ☸️ 13. Kubernetes Commands

### kubectl get pods

**Definition:** List pods

```bash
kubectl get pods
```

### kubectl apply

**Definition:** Deploy config

```bash
kubectl apply -f app.yaml
```

---

# 🔧 14. Services

### systemctl

**Definition:** Manage services

```bash
systemctl start nginx
systemctl status nginx
```

---

# 📜 15. Logs

### journalctl

**Definition:** View logs

```bash
journalctl -u nginx
```

---

# 🔑 16. SSH

### ssh

**Definition:** Remote login

```bash
ssh user@ip
```

---

# 🎯 Conclusion

This file covers **essential Linux + DevOps commands** required for:

* Interviews
* Real-time projects
* Daily DevOps tasks

---

# ❤️ Author

**Anil ❤️ Sushma**

