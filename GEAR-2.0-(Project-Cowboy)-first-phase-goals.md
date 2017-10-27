The overall purpose of Project Cowboy is to migrate the GEAR web application off of IBM's Rational System Architect (RSA) and replace those capabilities with Open Source technologies. 

IBM RSA has a significant set of capabilities that we are not planning to replicate through Project Cowboy. There are three major components that need to be developed in order to minimally replace RSA: 
- Access Control
- Database
- Web Edit of Enterprise Architecture (EA) data

### Access Control
GSA uses SecureAuth for its SAML Identity Provider. We are integrating with SecureAuth, using various Node.js libraries to validate a privileged user's identity and restrict access. Assigning privilege classes to users is managed within the GEAR application. 

### Database
MySQL is the open source database that has been selected to support Project Cowboy. 

### Web Edit
IBM's RSA has both a client application and a web interface for updating EA data. Project Cowboy (Phase 1) will replace the web interface with a minimal set of GEAR integrated edit forms. Later phases will enhance the functionality of the web edit interface, as well as provide additional management tools and change-history visibility on the read-only side of GEAR. 


