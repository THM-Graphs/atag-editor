FROM node:26-alpine

# Apply latest security patches to OS packages
RUN apk upgrade --no-cache

# Set working directory
WORKDIR /app

# Copy files to container
COPY . .

# Install dependencies including devDependencies
RUN npm install

# Expose port
EXPOSE 5173
# Start app
CMD ["npm", "run", "dev", "--", "--host"]
