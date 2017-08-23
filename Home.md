# Getting Started

### Novice:

It took me a while to work out how to build the new container, normally this is just done "automaticaly" using a docker 'create' or 'run' command.

@justifiably hasn't created a docker image, so you need to build your own.

I used:

`docker build -t musicip --label musicip github.com/justifiably/docker-musicip`

If you're lucky, this pulls all the necessary files from @justifiably's repo and builds a container, usually identified with a random alpha/numeric ID.

Then you need to setup the container with a run command like:

`docker run -d --name=musicip -p 10002:10002 -e PUID=500 -e PGID=500 -e TZ=Europe/London -v /mnt/media/music:/mnt/media/music -v /home/core/musicip:/home/musicip`

As that didn't really work for me, I forked his repo and modded things to suite my network & setup.

Basically I wanted to make the mmm.ini file and the database accessible to my host and hopefully LMS.


Then I used:  `docker build --no-cache -t musicip --label musicip github.com/Bodge-IT/docker-musicip`





# Info from https://github.com/justifiably/docker-musicip

## Headless MusicIP server in a Docker container

MusicIP runs very nicely serving up mixes of your local music,
especially in conjunction with Logitech Media Server.

Although it's a very old program by now (and unfortunately closed
source), I find it still makes mixes with a nice flavour, even better
than Echonest in some respects (when that was easily available before
Spotify made things difficult).

## Usage

The server is available on port 10002.  You can map directories
containing your music files as volumes so they are visible to the
server.  See the example `docker-compose.yml`.

See extensive information and binaries kindly maintained at
[Spicefly.com](http://www.spicefly.com), including 
[documentation of the API](http://www.spicefly.com/article.php?page=musicip-http).

## Tricks: changing file locations, types...

To interface with Logitech Media Server I use an nginx wrapper which
remaps some filenames and extensions, mainly for the historical reason
that I ripped most of my CDs and bought iTunes music in m4a format
before switching to Flac.  Unfortunately the Linux version of MusicIP
cannot read m4a files so I generated a shadow tree of lower bitrate
mp3 files (also handy for devices).

See `musicip.nginx` for how to do this with nginx, which seems to
work, more or less.  I find it a cleaner solution than the one which
is built into the Spicefly plugin, but YMMV.
