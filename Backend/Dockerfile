# 1. Image de base
FROM node:24-alpine

# 2. Dossier de travail dans le conteneur
WORKDIR /app

# 3. Dépendances d'abord (pour profiter du cache)
COPY package*.json ./
RUN npm ci --omit=dev
RUN rm -rf /usr/local/lib/node_modules/npm /usr/local/bin/npm /usr/local/bin/npx
# 4. Ensuite le code
COPY . .

# 5. Dossiers d'upload + droits pour l'utilisateur non-root
RUN mkdir -p uploads/courses uploads/docs uploads/avatars \
    && chown -R node:node /app

# 6. On quitte le mode administrateur
USER node

# 7. Port et environnement
ENV NODE_ENV=production
ENV PORT=5001
EXPOSE 5001

# 8. Test de santé
HEALTHCHECK --interval=30s --timeout=5s --start-period=20s --retries=3 \
  CMD node -e "fetch('http://127.0.0.1:5001/health').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"

# 9. Commande de démarrage
CMD ["node", "server.js"]