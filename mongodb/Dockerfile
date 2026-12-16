FROM mongo:7.0
COPY *.js /docker-entrypoint-initdb.d/

# Here master-data.js is the script available in catalogue documentation
# This is used to insert the products in the mongodb
# /docker-entrypoint-initdb.d/ this variable is used to run the scripts which are available.
# here *.js means --> all the scripts available in the path (mongodb folder). Those all scripts (master-data.js here) will be copied and placed in the location --> /docker-entrypoint-initdb.d/
# The scripts will run while mongodb is creating