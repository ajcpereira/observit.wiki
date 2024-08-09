# New function using ssh

We are using a timeline database, that means that we use a 'measurement': 'value', this can be 'cpu_usage': '80', that can only be int or float value.
Since this is a timeline database everything you do is time related, so, two choices, you specify the time when insert data to the database or you let the database insert the time based in it's time at the moment of the insert.

By rule we will use the time of the collection, for that we have a variable that you should include at the moment you grab the data from the system:
```
        int_timestamp = int(time.time())
```

When having multiple values you can build a list like this:

```
        influxdb_record = [
                         {"measurement": "temp",
                          "tags": {"system": args['name'], "resource_type": args['resources_types'], "host": host_name},
                          "fields": {"AmbTemp": intake_temp},
                          "time": int_timestamp
                          }
                     ]
```

        The tags are by rule needed and they come from the configuration file, when we call your function we will pass a dictionary with this data.

To simplify the process we have a class SendInflux that works like this:

```
        send_influxdb(str(args['repository']),
                      str(args['repository_port']),
                      args['repository_api_key'],
                      args['repo_org'],
                      args['repo_bucket'],
                      influxdb_record
                    )
```

        Also, the needed parameters are coming from the dictionary, so you just have to focus on building your influxdb_record.
   
When you create a new metric you can add it to an existing resource_types or you can create a new one, this is done in file functions_core/yaml_validate.py.

Let's assume you will create a new resource_types with the name 'my_resource', the metric name will be 'my_cpu_usage' and the function you will create is named 'f_my_cpu_usage'


edit functions_core/yaml_validate.py

on the "class AllowedMetrics":

    allowed_metrics = {
        'eternus_cs8000': [['fs_io','fs', 'cpu', 'mem', 'drives', 'medias', 'pvgprofile', 'net', 'fc', 'vtldirtycache'],
                           ['eternus_cs8000.eternus_cs8000_fs_io',
                            'linux_os.linux_os_fs','linux_os.linux_os_cpu', 'linux_os.linux_os_mem', 'eternus_cs8000.eternus_cs8000_drives', 
                            'eternus_cs8000.eternus_cs8000_medias', 'eternus_cs8000.eternus_cs8000_pvgprofile', 'linux_os.linux_os_net', 
                            'eternus_cs8000.eternus_cs8000_fc','eternus_cs8000_vtldirtycache']],
        'linux_os': [['cpu', 'mem', 'fs', 'net'],
                     ['linux_os.linux_os_cpu', 'linux_os.linux_os_mem', 'linux_os.linux_os_fs', 'linux_os.linux_os_net']],
        'fj_ism': [['temp'], ['ism_temp']],
        'my_resource': [['my_cpu_usage'], ['f_cpu_usage']]
    }


Under functions you will have files with the extension .py, they should map to the resource_types name, assuming you created a new one 'my_resource' you should create a 'my_resource.py' under the functions directory.

This is a template of the code it should exist:

```
import os, logging, subprocess, time, re
import pandas as pd
from functions_core.send_influxdb import *
from functions_core.secure_connect import *


def args_setup(args):

    if args['ip_bastion']:
          bastion=str(args['ip_bastion'])
    elif args['bastion']:
          bastion=str(args['bastion'])
    else:
          bastion=None

    if args['ip_host_keys']:
          host_keys=args['ip_host_keys']
    elif args['host_keys']:
          host_keys=args['host_keys']
    else:
          host_keys=None

    if args['alias']:
        hostname = args['alias']
    else:
        hostname = str(args['ip'])
        
    args['bastion']=bastion
    args['host_keys']=host_keys
    args['hostname']=hostname

    return args

def f_cpu_usage(**args):

    logging.debug("Starting f_cpu_usage")
    
    # Organize the args from ip calling specific function     
    args=args_setup(args)

    # Open ssh session
    try:
        ssh=Secure_Connect(str(args['ip']),args['bastion'],args['user'],args['host_keys'])
    except Exception as msgerror:
        logging.error(f"Failed to connect to {args['ip']} with error: {msgerror}")
        ssh.ssh_del()
        return -1
    
    logging.debug("This is my ssh session from the Class Secure_Connect %s" % ssh)
    

    ########## WILL EXECUTE MAIN SSH COMMANDS ###########################        
    try:
        cmd1="vlmcmd cstat"
        logging.debug(f"Command Line 1 - {cmd1}")
        stdout = ssh.ssh_run(cmd1)
        response = stdout.stdout
        logging.debug(f"Output of Command Line 1:\n {response}")
    except Exception as msgerror:
        logging.error(f"Failed the cmd execution in {args['ip']} with error {msgerror}")
        ssh.ssh_del()
        return -1

    timestamp = int(time.time())

    # Assuming 'output' contains the output of the command "vlmcmd cstat"
    #output = """
    #/cache/100: (exclusive) retention: 31.32% violated: 11 Volume(s)
    #used: 1.82% dirty: 69.56% retained: 0.04% clean: 22.50% free: 6.08%
    #
    #/cache/101: (exclusive) retention: 0.00%
    #used: 0.18% dirty: 38.81% retained: 0.00% clean: 54.95% free: 6.06%
    #
    #Virtual Volumes: 96297
    #
    #Home: 96187 Volume(s)
    #Restoring: 1 Volume(s)
    #Mounted: 109 Volume(s)
    #"""

    # Split the output string by lines
    lines = response.strip().split('\n')

    # Create a DataFrame from the lines
    df = pd.DataFrame({'Line': lines})

    # Filter rows containing '/cache' in the Line column
    cache_df = df[df['Line'].str.contains('/cache')].copy()

    # Reset the index of cache_df
    cache_df.reset_index(drop=True, inplace=True)

    # Extract filesystem names
    cache_df.loc[:, 'Filesystem'] = cache_df['Line'].str.split(':').str[0].str.strip()

    # Filter lines containing "dirty" values
    dirty_lines = df[df['Line'].str.contains('dirty')]['Line']

    # Extract "dirty" values from the filtered lines
    dirty_values = dirty_lines.str.extract(r'dirty:\s*([\d.]+)%').astype(float)

    # Reset the index of dirty_values DataFrame
    dirty_values.reset_index(drop=True, inplace=True)

    # Assign "dirty" values to the Dirty column
    cache_df.loc[:, 'Dirty'] = dirty_values

    # Drop unnecessary columns
    cache_df.drop(columns=['Line'], inplace=True)

    #print(cache_df.to_string(header=False, index=False))

    record = []
    # Populate the List
    for index, row in cache_df.iterrows():
        print(row['Filesystem'], row['Dirty'])
        record = record + [
            {"measurement": "fc",
            "tags": {"system": args['name'], "resource_type": args['resources_types'], "host": args['hostname'],
            "vtldirtycachefs": row['Filesystem']},
            "fields": {"dirty%": float(row['Dirty'])},
            "time": timestamp
            }]
        #Send
    
    # Send Data to InfluxDB
    if record:
        logging.debug("Data to be sent to DB by vtldirtycache:\n%s" % record)
        send_influxdb(str(args['repository']), str(args['repository_port']), args['repository_api_key'], args['repo_org'], args['repo_bucket'], record)
    else:
         logging.warning(f"There is no data to be sent to influxdb, are you in the correct system with the correct metrics?")
    logging.debug("Finished f_cpu_usage")

```