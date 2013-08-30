# Converting a command to an iobio url
We tried to keep iobio urls as close to their command line counter parts as possible. In its simplest a command can be converted to an iobio url by  replacing the program name with the webservice url (e.g. freebayes with http://freebayes.iobio.io), adding the options and arguments to a url parameter of 'cmd' (e.g. http://freebayes.iobio.io?cmd=<insert options and arguments>) and then url encoding that string. Everything builds from this basic approach.

## iobio url for a single webservice
### command
    tabix -h http://s3.amazonaws.com/1000genomes/release/20101123/interim_phase1_release/ALL.chr2.phase1.projectConsensus.genotypes.vcf.gz 2:4000000-4050000

### iobio url
    http://tabix.iobio.io/?cmd=-h%20'http://s3.amazonaws.com/1000genomes/release/20101123/interim_phase1_release/ALL.chr2.phase1.projectConsensus.genotypes.vcf.gz'%202:4000000-4050000