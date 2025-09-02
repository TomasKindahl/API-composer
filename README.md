# API docker composer

This repo intends to give some examples on how
to compose various docker containers providing
a data flows using REST API mechanisms.

Currently it implements the "orchestration" of
one [Flask based web
server](https://github.com/TomasKindahl/flask-API)
and a [Python based request
client](https://github.com/TomasKindahl/API-writer-py)
to demonstrate the sending of GET, POST and
DELETE requests on the server.

If you want to test it, clone both the above
repos and this one to reside side by side in
the same file directory, go down into the
directory `API-composer` and `docker compose`:

<pre>
cd API-composer
docker compose up
</pre>
