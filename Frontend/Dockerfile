# frontend/Dockerfile
FROM nginx:alpine

# Copiar el archivo HTML al directorio de nginx
COPY index.html /usr/share/nginx/html/

# Copiar configuración personalizada de nginx
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Crear usuario no-root para seguridad
RUN addgroup -g 1001 -S appgroup && \
    adduser -S -D -H -u 1001 -h /var/cache/nginx -s /sbin/nologin -G appgroup -g appgroup appuser

# Cambiar permisos
RUN chown -R appuser:appgroup /usr/share/nginx/html && \
    chown -R appuser:appgroup /var/cache/nginx && \
    chown -R appuser:appgroup /var/log/nginx && \
    chown -R appuser:appgroup /etc/nginx/conf.d && \
    # Crear directorio para PID de nginx
    mkdir -p /var/run/nginx && \
    chown -R appuser:appgroup /var/run/nginx

# Cambiar a usuario no-root
USER appuser

# Exponer puerto 8080 (no 80 porque no somos root)
EXPOSE 8080

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
  CMD curl -f http://localhost:8080/ || exit 1

# Comando para ejecutar nginx
CMD ["nginx", "-g", "daemon off;"]