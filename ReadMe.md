# ReadMe

## Wiki lokal mit Docker ausführen

```bash
docker run -d --rm -p 8050:4567 -v $(pwd):/wiki gollumwiki/gollum:v5.3.2 --ref develop
```

