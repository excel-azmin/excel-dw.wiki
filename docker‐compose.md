```
version: '3.7'
services:
  db:
    image: postgres:15.3
    command: postgres -c 'max_connections=1000'
    deploy:
      restart_policy:
        condition: on-failure
      placement:
        constraints:
          - node.labels.frappe-node.data == true
    environment:
      POSTGRES_DB: excel_dw
      POSTGRES_PASSWORD: EtL1deASE1sLC0rP
      POSTGRES_USER: excel
    networks:
      - excel-dw-network
    volumes:
      - postgres:/var/lib/postgresql/data
  redis:
    image: redis:7.0.12
    deploy:
      restart_policy:
        condition: on-failure
      placement:
        constraints:
          - node.labels.frappe-node.data == true 
    networks:
      - excel-dw-network
    volumes:
      - redis:/data
  superset:
    image: amancevice/superset:${VERSION?Variable VERSION not set}
    depends_on:
      - postgres
      - redis
    environment:
      MAPBOX_API_KEY: ${MAPBOX_API_KEY?Variable MAPBOX_API_KEY not set}
    deploy:
      restart_policy:
        condition: on-failure
      placement:
        constraints:
          - node.labels.frappe-node.data == true  
      labels:
        - "traefik.docker.network=traefik-public"
        - "traefik.enable=true"
        - "traefik.constraint-label=traefik-public"
        - "traefik.http.routers.superset-dw.rule=Host(`${SITE?Variable SITE not set}`)"
        - "traefik.http.routers.superset-dw.entrypoints=http"
        - "traefik.http.routers.superset-dw.middlewares=https-redirect"
        - "traefik.http.routers.superset-dw-https.rule=Host(`${SITE?Variable SITE not set}`)"
        - "traefik.http.routers.superset-dw-https.entrypoints=https"
        - "traefik.http.routers.superset-dw-https.tls=true"
        - "traefik.http.routers.superset-dw-https.tls.certresolver=le"
        - "traefik.http.services.superset-dw.loadbalancer.server.port=8088"
    configs:
      - source: excel_dw_config
        target: /etc/superset/superset_config.py
    networks:
      - excel-dw-network
      - frappe-network
      - traefik-public

  worker:
    image: amancevice/superset:${VERSION?Variable VERSION not set}
    deploy:
      restart_policy:
        condition: on-failure
      placement:
        constraints:
          - node.labels.frappe-node.data == true 
    depends_on:
      - db
      - redis
      - superset
    environment:
      MAPBOX_API_KEY: ${MAPBOX_API_KEY?Variable MAPBOX_API_KEY not set}
    configs:
      - source: excel_dw_config
        target: /etc/superset/superset_config.py
    networks:
      - excel-dw-network
      - frappe-network
      - traefik-public
    command: "celery --app=superset.tasks.celery_app:app"
volumes:
  postgres:
  redis:

configs:
  excel_dw_config:
    external: true  

networks:
  excel-dw-network:
    external: true
  traefik-public:
    external: true
  frappe-network:
    external: true
```