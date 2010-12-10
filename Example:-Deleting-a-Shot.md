Deleting an entity in Shotgun is pretty straightforward. No extraneous steps required.

```python
result = sg.delete("Shot", 40435) 
```

If the Shot was deleted successfully `result` will contain:

```python
True
```