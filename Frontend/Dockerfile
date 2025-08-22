# frontend/Dockerfile
FROM nginx:alpine

# Copiar los archivos del frontend
COPY index.html /usr/share/nginx/html/
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Exponer puerto 8080
EXPOSE 8080

# Health check (opcional)
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
  CMD curl -f http://localhost:8080/ || exit 1

# Ejecutar Nginx en primer plano
CMD ["nginx", "-g", "daemon off;"]