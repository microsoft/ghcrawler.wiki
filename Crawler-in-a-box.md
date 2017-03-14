For convenience, a Docker configuration for running the crawler is available. 

## Updating the default Metabase for Docker configurations:
The Metabase configured by default has some canned queries and a dashboard. If you want to clear that out and start fresh, do the following:

1. Ensure you're starting from a completely clean container (docker-compose down && docker-compose up).
1. Crawl a small org to populate Mongo so you have schema/sample data to work with.
1. Open the Metabase URL and configure the questions, dashboard, etc. you want
  1. REMEMBER: Any changes you make will be persisted
1. Copy the Metabase database by changing to the docker/metabase folder in the ospo-ghcrawler repository and running:

  ```
    docker cp docker_metabase_1:/var/opt/metabase/dockercrawler.db.mv.db .
  ```