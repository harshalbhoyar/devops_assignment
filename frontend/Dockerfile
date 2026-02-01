# Stage 1: Build stage
FROM node:20-alpine AS builder

WORKDIR /app

# Copy package files
COPY package.json package-lock.json* ./

# Install dependencies
RUN npm ci


# Copy application source
COPY . .

# Build the application
RUN npm run build


# Stage 2: Runtime stage
FROM node:20-alpine AS runtime

WORKDIR /app

# Create non-root user
RUN addgroup -S appuser && adduser -S -G appuser appuser

# Install serve to run the static files
RUN npm install --global serve

# Copy only necessary files from builder
COPY --from=builder --chown=appuser:appuser /app/dist ./dist

# Switch to non-root user
USER appuser

# Expose port
EXPOSE 5173

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=40s --retries=3 \
    CMD node -e "require('http').get('http://localhost:5173', (r) => {if (r.statusCode !== 200) throw new Error(r.statusCode)})"

# Start the application
CMD ["serve", "-s", "dist", "-l", "5173"]
