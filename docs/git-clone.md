# Get the M6 Files

!!! info "Download the M6 course files to your Virtual Machine."
    - Do this on Day 1, and again on any morning your VM has been reset.

This is a public, read-only repo of course files. You won't commit or push to it - just clone it and work from the local copy.


## Step 1: Open Terminal

Open **Terminal** on your Virtual Machine. It will open at: `C:\Users\Admin`


## Step 2: Navigate to your Desktop

```
cd Desktop
```


## Step 3: Clone the repository

```
git clone https://github.com/QAADE5/M6.git
```

This will create an `M6` folder on your Desktop.

!!! note "fatal: destination path 'M6' already exists"
    - Your VM was not reset - the files from an earlier day are still on your Desktop.
    - There is nothing to do, you are ready to start.


## Step 4: Confirm the files are there

```
cd M6
```

```
dir
```

You should see a folder for each day:

| Folder | Files |
|---|---|
| `day1/` | `sales.csv`, `orders.csv`, `products.csv` |
| `day2/` | `sales.csv`, `sales1.csv`, `sales2.csv` |
| `day3/` | `2019.csv`, `2020.csv`, `2021.csv`, `metadata.json`, `orders.zip` |

!!! success "You are ready to start"
