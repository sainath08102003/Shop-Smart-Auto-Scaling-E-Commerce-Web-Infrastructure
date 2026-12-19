# Commands used in the ShopSmart project

Everything else in the project (VPC, subnets, gateways, security groups, AMI, launch template, load balancer, Auto Scaling Group, SNS) was created in the AWS console. These are the commands I ran in a terminal, in the order I ran them.

Replace `YOUR_PUBLIC_IP`, `BASTION_PUBLIC_IP` and `PRIVATE_IP` with your own values. Never commit the `.pem` key file.

## Step 5: First server

Connect from my computer:

```bash
chmod 400 shopsmart-key.pem
ssh -i shopsmart-key.pem ubuntu@YOUR_PUBLIC_IP
```

Check the server and its internet access:

```bash
cat /etc/os-release
free -h
lsblk
df -h
ip a
curl https://checkip.amazonaws.com
```

Install Nginx and stress-ng (stress-ng is for the load test):

```bash
sudo apt update
sudo apt install -y nginx stress-ng
```

Create the website (the page is in `website/index.html`):

```bash
sudo mkdir -p /var/www/html
sudo nano /var/www/html/index.html
curl http://localhost
```

Prove it recovers:

```bash
sudo reboot
sudo systemctl stop nginx      # the page fails
sudo systemctl start nginx     # the page works again
sudo tail /var/log/nginx/access.log /var/log/nginx/error.log
```

## Step 6a: EBS storage

```bash
lsblk
sudo mkfs.ext4 /dev/nvme1n1
sudo mkdir /data
sudo mount /dev/nvme1n1 /data
echo "shopsmart test" | sudo tee /data/test.txt
```

After stopping and starting the instance from the console:

```bash
sudo mount /dev/nvme1n1 /data 
cat /data/test.txt
```

After modifying the volume to 8 GiB in the console:

```bash
sudo resize2fs /dev/nvme1n1
df -h
```

Detach and reattach test:

```bash
sudo umount /data
# detach and attach the volume in the console, then:
sudo mount /dev/nvme1n1 /data 
cat /data/test.txt
```

## Step 6b: Snapshot and restore

After creating a volume from the snapshot and attaching it:

```bash
lsblk
sudo mkdir /restore 
sudo mount /dev/nvme2n1 /restore
cat /restore/test.txt
sudo umount /data /restore
```
If `lsblk` shows a different disk name, use that name instead of `nvme2n1`.

## Step 6c: Checking the servers after making the AMI

On both the original and the AMI-launched server:

```bash
nginx -v
sha256sum /var/www/html/index.html
```

## Before Step 7: Log in to a private server through the bastion

```bash
ssh -i shopsmart-key.pem -J ubuntu@BASTION_PUBLIC_IP ubuntu@PRIVATE_IP
curl localhost
```

## Step 10b: High availability tests

On a web server, stop Nginx and watch the target turn Unhealthy:

```bash
sudo systemctl stop nginx
```

Create CPU load on both servers to trigger scale out:

```bash
stress-ng --cpu 2 --timeout 600s
```

## Step 10d: Incident (Nginx stopped on both servers)

Stop on both servers (after suspending ReplaceUnhealthy in the console):

```bash
sudo systemctl stop nginx
```

Fix on both servers:

```bash
sudo systemctl start nginx
sudo systemctl status nginx
```
