### Setup  

## Requirements  
A mysql server on port 3306 (default) like [xampp](https://www.apachefriends.org/download.html)  
[ElasticSearch](https://www.elastic.co/downloads/elasticsearch?tech=rtp&pg=en-elasticsearch-page&plcmt=hero&cta=eswt-24510-a) on port 9200 (default)  
&nbsp;&nbsp;&nbsp;&nbsp; You can edit the config in /config/elasticsearch.yml or just use [our config](https://github.com/TanyasiPills/ColorSync/blob/main/docs/elasticsearch.yml) (not recommended for production use)  

## Installation
1. Download the node packages  
`npm install`  
2. Create the .env file based on .env.example  
3. Generate the prisma client  
`npx prisma generate`  
4. Generate a database based on prisma  
`npx prisma db push`  

## Running
Start mysql  
Start ElasticSearch (run bin\elasticsearch.bat (or bin/elasticsearch on Linux))
Start the server  
`npm run start`

## Note
The backend reindexes the entire database on startup, which is not recommended for production use.
To disable in search/search.service.ts onModuleInit() change `await this.reindexDatabase();` to `await this.createIndex();`
