> This instruction is for Version 2 of the GH Mananger panel!

# Software installation

    sudo apt-get install git python-software-properties python g++ make
    sudo apt-get install nodejs npm
    ln -s /usr/bin/nodejs /usr/bin/node
    sudo npm -g install sails
    sudo npm -g install grunt
    sudo npm -g install forever

# Panel download
    
    cd /images
    git clone https://github.com/firebull/ghmanager.git
    cd /ghmanager
    ln -s dispetcher /images/dispetcher
    ln -s scripts /images/scripts
    
# Panel dispetcher tuning

    cd /images/dispetcher
    npm install
    npm install sails-mysql

    