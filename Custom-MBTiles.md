Welcome to the posm wiki!

To create a custom MBTiles archive containing Bing imagery for your area of interest, run the following steps on a computer connected to the internet (these assume that you have installed Node.js 4.x from https://nodejs.org/):

Initialization:

```bash	
mkdir /tmp/mbtiles
cd /tmp/mbtiles
npm install tl tilelive tilejson tilelive-http mbtiles tessera
```

Create the MBTiles archive using a zoom range (here: 1-4) and bounding box (`minX minY maxX maxY`; http://bboxfinder.com/ is useful for this). The larger the zoom range and bounding box are, the larger the MBTiles archive will be (and the longer it will take to produce it). (The URL template provided here is the same imagery that Bing makes available for use with the iD editor on OpenStreetMap.org.)

```bash
node_modules/.bin/tl copy -z 1 -Z 5 -b "-109.940186 38.406254 -107.561646 39.766325" "http://ecn.t0.tiles.virtualearth.net/tiles/a%7Bq%7D.jpeg?g=587&mkt=en-us&n=z" mbtiles://./bing.mbtiles
```

To preview the MBTiles locally, run `tessera` and open http://localhost:8080/ in a web browser. Hit control-c to quit.

```bash
node_modules/.bin/tessera mbtiles://./bing.mbtiles
```

To copy the MBTiles archive to a POSM device, connect to the POSM wireless and run (if the POSM is connected to the same wired network you are, use `posm.local` instead of `posm.io`):

```bash
scp bing.mbtiles root@posm.local:
```

Once the MBTiles archive has been copied to the POSM, move it into place and make it available for use with iD, etc.:

```bash
ssh root@posm.io
mkdir /opt/data/tiles
mv bing.mbtiles /opt/data/tiles

cat << EOF > /etc/tessera.conf.d/bing.json
{
  "/tiles/bing": "mbtiles:///opt/data/tiles/bing.mbtiles"
}
EOF

service tessera restart
```

Tiles should now be available using the URL template `http://posm.io/tiles/bing/{z}/{x}/{y}.png`. You can browse them directly via http://posm.io/tiles/bing/

To add them as a custom background to iD, open the background menu and add some custom imagery using the URL template `http://posm.io/tiles/bing/{z}/{x}/{y}.png`.

[screenshot should go here]