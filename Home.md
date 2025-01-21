Welcome to the CART wiki!

We will slowly migrate the documentation hosted on Google Docs toward this wiki. Thanks for your patience.

Meanwhile, the easiest way to try out the tool is (assuming you have docker installed):
1. Download the package
`docker pull ghcr.io/datakind/dk-routing:main`
2. Clone the repo
`https://github.com/datakind/dk-routing.git`
3. Navigate to the directory with the compose.yml file
`cd dk-routing/dkroutingtool`
4. Execute the command `docker compose up`

Installing make would allow you to also use the Makefile commands.

You can give a try with the default data, located at dkroutingtool/local_data, which is for the country of Monaco and a randomly picked set of locations.