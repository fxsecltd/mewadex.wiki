**For embedding wallet**, hosted on github.io, you need to add IFRAME tag with src parameter, pointing to https://fxsecltd.github.io/mewadex
Now, visitors of your site can get all features of MEWADEX exchange.

**NB** Current version of MEWADEX uses infura.io for access to Ethereum blockchain. If your project want to use another blockchain access method (your servers with go-eth or another external services), just add some words to your customers about changing blockchain access' address - corresponding field placed in lower part of interface page (CHANGE ADDRESS) - do not forget to set required protocol (currently, by default is has wss:// scheme for web sockets, having lowest overhead values, comparing with plain HTTP connections).  
