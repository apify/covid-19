FROM apify/actor-node:24

# Copy package manifests first so Docker can cache the dependency layer.
COPY package*.json ./

# SDK v4 needs the optional native dependency for local storage.
RUN npm install --omit=dev --include=optional

COPY . ./

CMD ["npm", "start", "--silent"]
