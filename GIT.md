# Git Operations

# 1. Initialize Git Repository

Initialize a new Git repository using the following command:

```bash
git init
```

### Explanation

- Creates a hidden `.git` directory
- Starts version tracking for the project

---

# 2. Add a File a.txt

Create a file named `a.txt`.

```bash
touch a.txt
```

Add the file to the staging area:

```bash
git add a.txt
```

### Explanation

- `git add` moves the file to the staging area
- Git prepares the file for commit

---

# 3. Make a Commit

Create the first commit:

```bash
git commit -m "Added a.txt"
```

### Explanation

- Saves the staged changes into Git history
- `-m` specifies the commit message

---

# 4. Create a Branch Called leaf

Create a new branch named `leaf`.

```bash
git branch leaf
```

Switch to the branch:

```bash
git checkout leaf
```

### Alternative Command

```bash
git switch leaf
```

---

# 5. Add a File b.txt

Create another file:

```bash
touch b.txt
```

Add it to the staging area:

```bash
git add b.txt
```

---

# 6. Create a Second Commit

Commit the changes:

```bash
git commit -m "Added b.txt"
```

---

# 7. Merge leaf into master

Switch back to the `master` branch:

```bash
git checkout master
```

### Alternative

```bash
git switch master
```

Merge the `leaf` branch:

```bash
git merge leaf
```

### Explanation

- Combines changes from `leaf` into `master`
- Git may create a merge commit

---

# 8. What is the Staging Area?

The staging area is an intermediate area between the working directory and the Git repository.

### Workflow

```text
Working Directory → Staging Area → Repository
```

### Purpose

- Helps organize changes before committing
- Allows selective commits
- Prepares files for version tracking

### Example

```bash
git add a.txt
```

This command places `a.txt` into the staging area.

---

# 9. Where is the HEAD Right Now?

`HEAD` is a pointer that refers to the currently active branch or commit.

---

## Example

If currently on `master`:

```text
HEAD → master
```

If switched to `leaf`:

```text
HEAD → leaf
```

---

## Check Current Branch

```bash
git branch
```

Example output:

```bash
* master
  leaf
```

The `*` symbol shows the current branch where `HEAD` is pointing.

---