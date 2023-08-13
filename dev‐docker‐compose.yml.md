```

version: '3.7'
services:
  db:
    image: postgres:15.3
    command: postgres -c 'max_connections=1000'
    deploy:
      restart_policy:
        condition: on-failure
    environment:
      POSTGRES_DB: superset
      POSTGRES_PASSWORD: superset
      POSTGRES_USER: superset
    networks:
      - excel-dw-network
    volumes:
      - postgres:/var/lib/postgresql/data
  redis:
    image: redis:7.0.12
    deploy:
      restart_policy:
        condition: on-failure
    networks:
      - excel-dw-network
    volumes:
      - redis:/data
  superset:
    image: amancevice/superset:${VERSION?Variable VERSION not set}
    depends_on:
      - db
      - redis
    environment:
      MAPBOX_API_KEY: ${MAPBOX_API_KEY?Variable MAPBOX_API_KEY not set}
    deploy:
      restart_policy:
        condition: on-failure
    ports:
      - "9099:8088"  
    volumes:
       - ./superset_config.py:/etc/superset/superset_config.py
    networks:
      - excel-dw-network

  worker:
    image: amancevice/superset:${VERSION?Variable VERSION not set}
    deploy:
      restart_policy:
        condition: on-failure
    depends_on:
      - db
      - redis
      - superset
    environment:
      MAPBOX_API_KEY: ${MAPBOX_API_KEY?Variable MAPBOX_API_KEY not set}
    volumes:
       - ./superset_config.py:/etc/superset/superset_config.py
    networks:
      - excel-dw-network
    command: "celery --app=superset.tasks.celery_app:app"
volumes:
  postgres:
  redis:


networks:
  excel-dw-network:
    external: false

```