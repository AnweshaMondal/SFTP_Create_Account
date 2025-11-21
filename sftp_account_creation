#!/bin/bash
 
# Prompt for SFTP username

ACCOUNT="$1"
 
# Check if user exists

if grep -q "^$ACCOUNT:" /etc/passwd; then

  echo "User $ACCOUNT already exists. Aborting."

  exit 1

fi
 
# Create sftponly group if it doesn't exist

if ! getent group sftponly > /dev/null; then

  groupadd sftponly

  echo "Group sftponly created."

fi
 
# Create base directories for SFTP home and keys

BASE_DIR="/mnt/efs/$ACCOUNT"

KEYS_BASE="/home/ubuntu/sftp_keys/$ACCOUNT"
 
mkdir -p "$BASE_DIR/data"

mkdir -p "$BASE_DIR/.ssh"

mkdir -p "$KEYS_BASE"
 
# Add SFTP user with no shell login

useradd -g sftponly -d "$BASE_DIR" -s /sbin/nologin "$ACCOUNT"
 
# Set ownership and permissions for directories

chown -R "$ACCOUNT:sftponly" "$BASE_DIR/data" "$BASE_DIR/.ssh"

chmod 700 "$BASE_DIR/data" "$BASE_DIR/.ssh"
 
# Generate RSA 2048 key in PEM format

ssh-keygen -t rsa -b 2048 -m PEM -C "$ACCOUNT@$(hostname)" -f "$KEYS_BASE/${ACCOUNT}_rsa_2048" -N ""
 
# Generate RSA 5012 key in PEM format

ssh-keygen -t rsa -b 5012 -m PEM -C "$ACCOUNT@$(hostname)" -f "$KEYS_BASE/${ACCOUNT}_rsa_5012" -N ""
 
# Convert PEM keys to PPK format using puttygen (ensure putty-tools installed)

if command -v puttygen >/dev/null 2>&1; then

  puttygen "$KEYS_BASE/${ACCOUNT}_rsa_2048" -o "$KEYS_BASE/${ACCOUNT}_rsa_2048.ppk"

  puttygen "$KEYS_BASE/${ACCOUNT}_rsa_5012" -o "$KEYS_BASE/${ACCOUNT}_rsa_5012.ppk"

else

  echo "Warning: puttygen not found. Install putty-tools to generate .ppk files."

fi
 
# Set ownership of key folder and all contents to ubuntu:ubuntu

chown -R ubuntu:ubuntu "$KEYS_BASE"
 
# Create authorized_keys file and add public keys

cat "$KEYS_BASE/${ACCOUNT}_rsa_2048.pub" > "$BASE_DIR/.ssh/authorized_keys"

cat "$KEYS_BASE/${ACCOUNT}_rsa_5012.pub" >> "$BASE_DIR/.ssh/authorized_keys"
 
# Set ownership and permissions for authorized_keys

chown "$ACCOUNT:sftponly" "$BASE_DIR/.ssh/authorized_keys"

chmod 600 "$BASE_DIR/.ssh/authorized_keys"
 
echo "SFTP account '$ACCOUNT' created successfully."

echo "Keys saved in $KEYS_BASE"

echo "Public keys added to $BASE_DIR/.ssh/authorized_keys"

echo "Private keys (.pem and .ppk) ready for use."
 
 
