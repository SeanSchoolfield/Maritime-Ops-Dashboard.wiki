These instructions are to assist installing PostgreSQL and PostGIS to host a local test DB environment. Official documentation on how to install PostgreSQL can be found [here](https://www.postgresql.org/download/).

# Installing PostgreSQL on Windows
- Download from site: https://www.enterprisedb.com/downloads/postgres-postgresql-downloads
- Follow installation wizard
    - Things to note:
        - Advised to select first 3 components on Select Components, since that gives you the server, pgAdmin GUI, Stack Builder to install additional tools (PostGIS). You can select cmdline tools as well if you want.
        - You HAVE to provide the superuser password for postgres
        - It'll most likely assign port 5432, but make sure to note it.
    - All others, just hit next

### Installing PostGIS extensions on Windows
- Select "Launch Stack Builder on Exit" after installation finishes
- Select the PostgreSQL "on port <port you remembered, right?>", and select Next.
- Expand "Spatial Extensions" and check the PostGIS bundle. Next.
- Select Next when prompted for a Download directory. You can change it if you wish
- Select Next to begin installation
    - When prompted to restart, select no, or "restart later" so the installation fully completes.
- Agree to EULA
- Next all the way through till Installation is complete. Select Close to leave installer.
- Select Finish to leave Stack Builder
- To launch the PostgreSQL gui, search for pgAdmin 4 in the Start menu

### Connecting to local database
- Open up pgAdmin
- Select "Add New Server"
- Under General, enter "localhost" in the Name field
- Under Connection tab, enter "localhost" in Host name/address field
- Enter the password created for postgres user in the Password field
- Select save


### Loading GFW data
(Have not done yet. If you do, please update this page with what you did)

# Installing on macOS
- Download from site: https://www.enterprisedb.com/downloads/postgres-postgresql-downloads
- Mac can install using homebrew: `brew install postgresql@17`
(Assuming guided install like windows, but I'm not sure what else might need to be done)

### Installing PostGIS
(Assuming guided install like windows, but I'm not sure what else might need to be done. If you know, please update this page.)

### Importing GFW data
(Assuming guided install like windows, but I'm not sure what else might need to be done. If you know, please update this page.)

# Installing on RHEL
- Install repo
sudo dnf install -y https://download.postgresql.org/pub/repos/yum/reporpms/F-39-x86_64/pgdg-fedora-repo-latest.noarch.rpm

- Install PostgreSQL
sudo dnf install -y postgresql-server

- initialize DB
sudo postgresql-setup --initdb

- Start DB
`sudo systemctl start postgresql`

- to enable DB to auto start...
`sudo systemctl enable postgresql`

### Launch PostgreSQL shell
`sudo -u postgres psql`

### installing postgis
`sudo dnf -y install postgis`

- Restart PostgreSQL if already started
`systemctl restart postgresql`

- launch psql

- enable postGIS in DB
`postgres=# create extension postgis;`

### import GFW data into db
create table demo (columns in csv);
copy demo from `./gfw-data/*.csv` with (format csv);