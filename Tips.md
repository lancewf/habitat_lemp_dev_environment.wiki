In the deployed container: 
* `/hab/svc` is used to storing files from a running package. 
* `/hab/pkgs` has all the file for each package dependency and your custom files. 
* $pkg_prefix is equal to {{pkg.prefix}} in templates files
* {{pkgPathFor "core/nginx"}} is an example of how to get the path for a dependency's package folder. 
* {{pkg.svc_config_path}} is the location where your custom files should run. 
* {{pkg.svc_data_path}} is not available until it is deployed.


Remember the docker rule. Each service should run in its own container. 