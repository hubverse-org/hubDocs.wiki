## Error: `No solution found when resolving dependencies`

add this to your .zshrc/.bashrc to prevent conda from strong-arming itself to be the default python manager:

```
conda deactivate
```

Based on the following concepts: 

https://docs.astral.sh/uv/concepts/python-versions/#discovery-of-python-versions
https://docs.astral.sh/uv/concepts/python-versions/#project-python-versions