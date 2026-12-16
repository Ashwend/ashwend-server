# Ashwend server licence

Ashwend, its dedicated server and the container image
`ghcr.io/ashwend/ashwend-server` belong to Dannie Hansen Consulting ApS, a
company in Denmark ("we"). Running an Ashwend server is free. This licence
says what you may do with the server and with the files in this repository.
By running the server, you accept it.

## What you may do

- Run Ashwend servers, from the image or through a game panel, on machines you
  own or rent, as many as you like.
- Rent Ashwend servers out to others if you are a hosting company, and copy the
  image into your own registry to do so.
- Let anyone play on your server, set its rules and moderate it.
- Take donations, charge for access, and offer perks that do not change how the
  game plays.
- Use and change the files in this repository, such as the compose file and
  the panel egg, to set your servers up.
- Use the name Ashwend, and screenshots and videos you take of the game, to say
  what your server is and to invite players to it.

## What you may not do

- Sell anything that changes how the game plays, such as items, resources,
  kits or ranks with powers, for real money.
- Call your server official, or suggest that we run, endorse or sponsor it.
  The servers we run are the ones the game lists under Official.
- Take the game out of the image, or play it from there. The image holds the
  whole game so that it can run the server; it does not give you a copy to
  play, and players still need Ashwend on Steam to join.
- Change, decompile or reverse engineer the server, except as far as the law
  allows.
- Copy or share the image, or anything in it, except to run servers as this
  licence allows.
- Use the server to collect players' data for anything but running it, or to
  break the law.

## Your server and your players

You run your server, so you answer for it: its rules, its moderation and what
happens on it. Our terms for our official servers do not apply on yours.

A server keeps data about its players: their Steam IDs and display names with
the world, their IP addresses in its log, and its ban list and moderation log
(see [Administration](docs/administration.md)). You decide what happens to that
data, so under the EU's General Data Protection Regulation (GDPR), and laws
like it elsewhere, you are responsible for it, not us. Tell your players what
your server keeps and why, and keep it no longer than you need. Other laws on
online services, such as the EU's Digital Services Act, may apply to your
server too.

## Software by others

The image also holds software that is not ours: the operating system it runs
on, Valve's Steam libraries and the open-source code built into the server.
Each keeps its own licence, which this one does not change. The open-source
licences are in `/usr/share/doc/ashwend/THIRD_PARTY_NOTICES.txt` in the image.

## Changes and ending

We may change the server, stop publishing it, or change this licence; the
version in this repository applies. If you break this licence, we may end it
for you, and you must then stop running Ashwend servers.

## No warranty

The server is provided as it is, with no promise that it works, keeps your
world safe or suits your purpose. As far as the law allows, we are not liable
for any loss from running it. Nothing here limits liability that the law does
not let us limit, or takes away rights the law gives you as a consumer.

## Law and contact

Danish law governs this licence. Questions go to contact@ashwend.com.
