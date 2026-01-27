# SSH Key Rotation Checklist

**Why:** SSH key fragment may have been exposed in Claude feedback during testing

## Step 1: Generate New Key (keep old key intact!)

```bash
cd ~/.ssh

# Generate new key with a NEW filename - don't overwrite the old one yet!
# The -C flag is just a label to identify the key. Options:
#   - Email: "al@newgraphenvironment.com"
#   - Machine + person: "m1-al" or "macbook-pro-al"
#   - Both: "al@newgraph-m1"
ssh-keygen -t ed25519 -C "al@newgraphenvironment.com" -f ~/.ssh/id_ed25519_new
# Press Enter twice (no passphrase)
```

**Result:** You now have `~/.ssh/id_ed25519_new` (new key) AND your old key still works

## Step 2: Update Shared Server (BEFORE anything else!)

You tunnel to a shared PostgreSQL server. You need to add your new key there while you can still connect with the old key.

```bash
# Add new public key to the shared server's authorized_keys
ssh newgraph@ipaddress "echo '$(cat ~/.ssh/id_ed25519_new.pub)' >> ~/.ssh/authorized_keys"

# Test the new key works
ssh -i ~/.ssh/id_ed25519_new newgraph@ipaddress echo "new key works!"
```

**If the test fails:** Don't proceed - your new key isn't set up correctly on the server.

## Step 3: Copy New Public Key

```bash
cat ~/.ssh/id_ed25519_new.pub
```

**Copy the entire output** (starts with `ssh-ed25519`, ends with your label/comment)

## Step 4: Add to GitHub

1. Go to: https://github.com/settings/keys
2. Click **"New SSH key"**
3. Title: "MacBook - Jan 2026"
4. Paste the public key from Step 3
5. Click **"Add SSH key"**

**Test it works:**
```bash
ssh -T git@github.com
# Should say: "Hi [username]! You've successfully authenticated"
```

## Step 5: Verify Everything Works

```bash
# Test git operations work
cd ~/Projects/repo/sred-2025-2026
git pull
git push

# If that works, you're done!
```

## Step 6: Clean Up

Once everything works:

```bash
# Move new key to default location
mv ~/.ssh/id_ed25519_new ~/.ssh/id_ed25519
mv ~/.ssh/id_ed25519_new.pub ~/.ssh/id_ed25519.pub

# Delete old keys
rm ~/.ssh/id_rsa ~/.ssh/id_rsa.pub 2>/dev/null

# Remove old key from shared server
# Delete old RSA key (keeps ed25519 keys intact)

ssh newgraph@ipaddress "sed -i '/airvine@Allans-MacBook-Pro.local/d' ~/.ssh/authorized_keys"

# Or manually edit: ssh newgraph@ipaddress "nano ~/.ssh/authorized_keys"

# Delete this checklist
rm ~/Projects/repo/sandbox-runtime-testing/SSH-KEY-ROTATION-TODO.md
```

## Troubleshooting

**"Permission denied (publickey)" error:**
- Make sure you added the key to the right service
- Check you copied the PUBLIC key (.pub), not the private key
- Try: `ssh-add ~/.ssh/id_ed25519_new`

**Can't connect to shared server:**
- Make sure you're testing with the new key: `ssh -i ~/.ssh/id_ed25519_new newgraph@ipaddress`
- Check the key was appended correctly: `ssh newgraph@ipaddress "cat ~/.ssh/authorized_keys"`

**"Can't find the SSH settings" on a service:**
- Google: "[service name] add ssh key"
- Usually under Settings → Security or Settings → SSH Keys

## Why This Isn't a Big Deal

- You're just swapping one key for another
- Everything using the OLD key will start using the NEW key
- It's like getting a new house key - just need to give copies to the right places
- Once done, you won't think about it again

---

**Critical order of operations:**
1. Generate new key (keep old key working!)
2. Add new key to shared server (while old key still works)
3. Add new key to GitHub
4. Test everything
5. Then clean up old keys
