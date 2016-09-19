To run the POSM replay tool, 2 pieces of data are necessary:

1. the original OSM extract (XML, PBF, or POSM bundle from export.posm.io)
2. a current database dump of the `osm` database on the POSM where edits have occurred

To obtain the latter, first connect to the POSM using `ssh` (using a computer connected to the POSM wireless network):

```bash
ssh root@posm.io
```

Then create a database backup:

```bash
sudo -u postgres pg_dump -d osm > /tmp/osm.sql
```

Log out:

```bash
exit
```

Back on the computer connected to the POSM network, copy the database backup from the POSM device:

```
scp root@posm.io:/tmp/osm.sql .
```