# LKS Kab. Banyumas 2025 — Cloud Computing Infrastructure (IaC)

Implementasi arsitektur cloud *High-Availability*, *Auto-Scaling*, dan terisolasi menggunakan **AWS CloudFormation** modular (6 stack terpisah yang saling terhubung melalui *Cross-Stack Exports*).

Proyek ini dirancang agar dapat diuji secara **offline/lokal menggunakan AWS Emulator (port `9297`)** maupun di-deploy langsung ke **AWS Cloud (AWS Academy / Console)** di region `us-east-1`.


## Struktur Direktori & Stack

```text
LKSBANYUMAS2025/
├── vpc-subnets.yaml       # Stack 1: VPC, IGW, 2 Public & 2 Private Subnets (Multi-AZ)
├── security-group.yaml    # Stack 2: SG-LB (publik) & SG-Apps (isolasi internal)
├── nat-routing.yaml       # Stack 3: NAT Instance EC2 & Public/Private Route Tables
├── s3-buckets.yaml        # Stack 4: App Bucket (Publik) & Logs Bucket (Lifecycle)
├── storage-db.yaml        # Stack 5: EFS (Mount Targets) & RDS MariaDB 10.6
├── compute-alb.yaml       # Stack 6: ALB, Target Group, Launch Template & ASG
└── README.md              # Dokumentasi lengkap proyek
```

### Rincian 6 Stack & Cross-Stack Exports

| Urutan | Nama Stack | File Template | Resource Utama | Output yang Diekspor (`ExportName`) |
| --- | --- | --- | --- | --- |
| **1** | `lks-01-vpc` | `vpc-subnets.yaml` | VPC `20.2.0.0/16`, IGW, Public Subnet 1 (`1a`), Public Subnet 2 (`1b`), Private Subnet 1 (`1a`), Private Subnet 2 (`1b`) | `lks-vpc-id`, `lks-igw-id`, `lks-public-subnet-1`, `lks-public-subnet-2`, `lks-private-subnet-1`, `lks-private-subnet-2` |
| **2** | `lks-02-sg` | `security-group.yaml` | `SG-LB` (buka port 80 & 443 ke `0.0.0.0/0`), `SG-Apps` (port 5000 dari `SG-LB`, port 3306, 2049, & traffic internal VPC) | `lks-sg-lb-id`, `lks-sg-apps-id` |
| **3** | `lks-03-routing` | `nat-routing.yaml` | NAT Instance `t2.micro` di Public Subnet 1, Public Route Table (`0.0.0.0/0` -> IGW), Private Route Table (`0.0.0.0/0` -> NAT Instance) | `lks-nat-instance-id`, `lks-public-rt-id`, `lks-private-rt-id` |
| **4** | `lks-04-s3` | `s3-buckets.yaml` | App Bucket (Public Read Policy + Versioning), Logs Bucket (Privat + Versioning + Lifecycle 30 hari `GLACIER`, 365 hari `Expire`) | `lks-app-bucket-name`, `lks-logs-bucket-name` |
| **5** | `lks-05-storage-db` | `storage-db.yaml` | EFS (`generalPurpose`, encrypted) + 2 Mount Targets, DB Subnet Group (Multi-AZ), RDS MariaDB `10.6` (`db.t3.micro`, privat) | `lks-efs-id`, `lks-rds-endpoint` |
| **6** | `lks-06-compute` | `compute-alb.yaml` | Internet-facing ALB (port 80 -> Target Group port 5000), Launch Template (UserData auto-mount EFS), Auto Scaling Group (`1–4` instance) | `lks-alb-dns` |

---

## Prasyarat & Persiapan Lingkungan

### Kebutuhan Perangkat Lunak
* **AWS CLI v2** terpasang di Windows.
* **AWS Emulator lokal** berjalan di `https://localhost:9297` dengan file sertifikat `ca.pem` (atau akun AWS Academy aktif jika diuji di cloud).
* **VSCode** dengan ekstensi *AWS Infrastructure Composer* (opsional, untuk melihat visualisasi diagram `.yaml` secara offline).

### Konfigurasi Variabel Environment (PowerShell)
Buka terminal PowerShell di direktori proyek dan jalankan blok ini setiap kali membuka sesi terminal baru:

```powershell
$env:AWS_ACCESS_KEY_ID="test"
$env:AWS_SECRET_ACCESS_KEY="test"
$env:AWS_DEFAULT_REGION="us-east-1"
$env:AWS_ENDPOINT_URL="https://localhost:9297"
$env:AWS_CA_BUNDLE="D:\AWS_Emulate\ca.pem"
```

---

## Cara Menjalankan (Deployment Awal)

Deploy **wajib dilakukan secara berurutan dari 1 sampai 6** karena stack berikutnya mengimpor nilai output (`!ImportValue`) dari stack sebelumnya.

```powershell
# 1. Fondasi Jaringan (VPC, IGW, Public & Private Subnets)
aws cloudformation create-stack --stack-name lks-01-vpc --template-body file://vpc-subnets.yaml --capabilities CAPABILITY_AUTO_EXPAND

# 2. Firewall / Security Groups
aws cloudformation create-stack --stack-name lks-02-sg --template-body file://security-group.yaml --capabilities CAPABILITY_AUTO_EXPAND

# 3. NAT Instance & Route Tables
aws cloudformation create-stack --stack-name lks-03-routing --template-body file://nat-routing.yaml --capabilities CAPABILITY_AUTO_EXPAND

# 4. Object Storage (S3 App & Logs Bucket)
aws cloudformation create-stack --stack-name lks-04-s3 --template-body file://s3-buckets.yaml --capabilities CAPABILITY_AUTO_EXPAND

# 5. Shared File Storage (EFS) & Database (RDS MariaDB)
aws cloudformation create-stack --stack-name lks-05-storage-db --template-body file://storage-db.yaml --capabilities CAPABILITY_AUTO_EXPAND

# 6. Application Load Balancer, Launch Template & Auto Scaling Group
aws cloudformation create-stack --stack-name lks-06-compute --template-body file://compute-alb.yaml --capabilities CAPABILITY_AUTO_EXPAND
```

---

## Verifikasi Setiap Lapisan Infrastruktur

Setelah seluruh perintah di atas dijalankan, verifikasi bahwa setiap komponen aktif dengan perintah berikut:

### 1. Cek Status Seluruh Stack CloudFormation
```powershell
aws cloudformation list-stacks --stack-status-filter CREATE_COMPLETE UPDATE_COMPLETE --query "StackSummaries[*].{Stack:StackName,Status:StackStatus}" --output table
```
*Hasil yang diharapkan:* Keenam stack (`lks-01-vpc` s.d. `lks-06-compute`) berstatus `CREATE_COMPLETE`.

### 2. Cek Distribusi Subnet & Availability Zone
```powershell
aws ec2 describe-subnets --filters "Name=cidr-block,Values=20.2.*" --query "Subnets[*].{Name:Tags[?Key=='Name']|[0].Value,AZ:AvailabilityZone,CIDR:CidrBlock}" --output table
```
*Hasil yang diharapkan:* 2 subnet berada di `us-east-1a` dan 2 subnet berada di `us-east-1b`.

### 3. Cek S3 Buckets, Versioning & Lifecycle Rule
```powershell
aws s3 ls
aws s3api get-bucket-versioning --bucket lks-app-bucket-banyumas-2025
aws s3api get-bucket-lifecycle-configuration --bucket lks-logs-bucket-banyumas-2025
```
*Hasil yang diharapkan:* Kedua bucket tampil, status versioning `Enabled`, dan Logs Bucket memiliki aturan transisi ke `GLACIER` (30 hari) serta kedaluwarsa (365 hari).

### 4. Cek EFS & RDS MariaDB Endpoint
```powershell
aws efs describe-file-systems --query "FileSystems[*].{ID:FileSystemId,State:LifeCycleState}" --output table
aws rds describe-db-instances --query "DBInstances[*].{ID:DBInstanceIdentifier,Engine:Engine,Status:DBInstanceStatus,Endpoint:Endpoint.Address}" --output table
```
*Hasil yang diharapkan:* EFS berstatus `available` dan RDS berstatus `available` dengan endpoint internal di subnet privat.

### 5. Cek Load Balancer DNS & Auto Scaling Group
```powershell
aws cloudformation describe-stacks --stack-name lks-06-compute --query "Stacks[0].Outputs" --output table
aws autoscaling describe-auto-scaling-groups --query "AutoScalingGroups[*].{Name:AutoScalingGroupName,Min:MinSize,Desired:DesiredCapacity,Max:MaxSize,Instances:length(Instances)}" --output table
```
*Hasil yang diharapkan:* DNS ALB tampil dan jumlah instance di ASG sesuai kapasitas `Desired` (2 instance).

---

## Memperbarui Stack (`update-stack`)

Jika melakukan perubahan konfigurasi pada salah satu file `.yaml`, gunakan perintah `update-stack`:

```powershell
aws cloudformation update-stack --stack-name lks-06-compute --template-body file://compute-alb.yaml --capabilities CAPABILITY_AUTO_EXPAND
```

---

## Menghapus Infrastruktur (`cleanup`)

Penghapusan **wajib dilakukan secara terbalik dari urutan 6 ke 1** agar tidak gagal akibat ketergantungan *Cross-Stack Exports*. Sebelum menghapus stack `lks-04-s3`, kosongkan isi kedua bucket S3 terlebih dahulu (termasuk versi objek jika ada).

1. Hapus Stack Compute & ALB
```powershell
aws cloudformation delete-stack --stack-name lks-06-compute
```
2. Hapus Stack EFS & RDS
```powershell
aws cloudformation delete-stack --stack-name lks-05-storage-db
```
3. Kosongkan & Hapus Stack S3
```powershell
aws s3 rm s3://lks-app-bucket-banyumas-2025 --recursive
aws s3 rm s3://lks-logs-bucket-banyumas-2025 --recursive
aws cloudformation delete-stack --stack-name lks-04-s3
```
4. Hapus Stack NAT & Routing
```powershell
aws cloudformation delete-stack --stack-name lks-03-routing
```
5. Hapus Stack Security Groups
```powershell
aws cloudformation delete-stack --stack-name lks-02-sg
```
6. Hapus Stack VPC & Subnets
```powershell
aws cloudformation delete-stack --stack-name lks-01-vpc
```


## Troubleshooting Umum

- Export with name ... cannot be deleted as it is in use: Anda menghapus stack dari urutan bawah ke atas. Hapus stack yang mengimpor nilai tersebut terlebih dahulu (urutan 06 turun ke 01).
- BucketNotEmpty saat menghapus lks-04-s3: Karena Versioning aktif, penghapusan biasa tidak menghapus versi lama. Hapus seluruh Object Versions dan Delete Markers sebelum menjalankan delete-stack.
- SSL: CERTIFICATE_VERIFY_FAILED di Emulator Lokal: Pastikan variabel $env:AWS_CA_BUNDLE sudah mengarah ke file ca.pem yang valid pada sesi PowerShell aktif.
- EC2 gagal me-mount EFS: Pastikan Security Group SG-Apps mengizinkan traffic masuk pada port NFS (2049) dari sesama SG-Apps atau CIDR VPC 20.2.0.0/16.

## Checklist Migrasi ke Akun AWS Asli

- Hapus Variabel Emulator: Hapus $env:AWS_ENDPOINT_URL dan $env:AWS_CA_BUNDLE dari sesi terminal agar CLI mengarah ke AWS Cloud resmi.
- Kredensial IAM / AWS Academy: Masukkan AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, dan AWS_SESSION_TOKEN dari menu AWS Details di AWS Academy Learner Lab.
- Nama Bucket S3 Unik Global: Pastikan nama bucket di s3-buckets.yaml unik secara global agar tidak bentrok dengan akun AWS lain.
- AMI ID & Key Pair: Sesuaikan ImageId (Amazon Linux 2023 / Ubuntu terbaru di us-east-1) dan KeyName pada nat-routing.yaml serta compute-alb.yaml.
