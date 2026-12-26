# Updating an IP allow list with Python

[Read the script](update_allow_list.py)

I used Python to read a text file, split it into individual entries and remove addresses that matched a revocation list. Iterating over the revocation list keeps the loop independent of changes to the allow list.

## Try the lab

In a separate practice folder, place the script beside a file named `allow_list.txt` containing these sample entries.

```text
192.168.25.60
192.168.97.225
192.168.6.9
```

Run `python update_allow_list.py` from that folder. Open the file again to verify that only the first and last addresses remain.

**Limitations.** The script overwrites the file and assumes unique entries. Python’s remove method deletes only the first match. Use a disposable copy for this exercise.
