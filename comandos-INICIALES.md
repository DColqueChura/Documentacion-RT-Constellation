## Permissions
### Permission to execute the startup script
```bash
sudo chmod +x ./start_rt_monitor.sh
```

## 1) Run the RabbitMQ server (Event and Results servers)

### Clear the mnesia and logs folders, and the .erlang.cookie file
```bash
sudo rm -rf mnesia/ logs/ .erlang.cookie
```

### Stop the RabbitMQ server
```bash
sudo service rabbitmq-server stop
```

### Kill any running beam.smp processes emergency 
```bash
sudo pkill -u root beam.smp
```

## 2) Run the RT-Monitor and the RT-Toolbox components
### Activate the virtual enviroment
```bash
source .venv/bin/activate
```

### Run the monitor
```bash
source .venv/bin/activate
python -m rt_monitor.rt_monitor_sh ../rt-monitor-example-app/specification/spec_regex_visual.toml --rabbitmq_config_file=../rabbitmq-infrastructure/rabbitmq-infrastructure-local-servers.toml --log_file=../rt-monitor-example-app/monitor.log
```
Cambios: 
- En lugar de usar --rabbitmq_config_file, ahora espera simplemente -r

- En lugar de usar --log_file, ahora espera simplemente -lf
```
python rt_monitor/__main__.py ../rt-monitor-example-app/specification/spec_regex_visual.toml -r ../rabbitmq-infrastructure/rabbitmq-infrastructure-local-servers.toml -lf ../rt-monitor-example-app/monitor.log
```

### Run the results logger
```bash
source .venv/bin/activate
python rt_toolbox/rt_results_logger/__main__.py ../rt-monitor-example-app/results_log.csv -r ../rabbitmq-infrastructure/rabbitmq-infrastructure-local-servers.toml -lf ../rt-monitor-example-app/results_log.log
```

### Run the events reader
```bash
source .venv/bin/activate
python rt_toolbox/rt_events_reader/__main__.py ../rt-monitor-example-app/events-buggy.csv -r ../rabbitmq-infrastructure/rabbitmq-infrastructure-local-servers.toml -lf ../rt-monitor-example-app/event_reader.log
```

### Run the events writer
```bash
source .venv/bin/activate
python rt_toolbox/rt_events_writer/__main__.py ../rt-monitor-example-app/events-prueba.csv -r ../rabbitmq-infrastructure/rabbitmq-infrastructure-local-servers.toml -lf ../rt-monitor-example-app/event_writer.log
```

## Emergency: Kill any running beam.smp processes
### Check for any running beam.smp processes
```bash
ps aux | grep beam.smp
```

### Kill any running beam.smp processes
```bash
kill -9 <PID>
```

except FileNotFoundError as e:
                logger.error(f"File not found for component [ {device_name} ]. Detalle real: {e}")
                #raise ComponentsSpecificationError()
                raise e