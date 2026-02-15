# ============================================
# Backend Dockerfile - Multi-stage build
# ============================================

# Stage 1: Install dependencies
FROM node:18-alpine AS deps
WORKDIR /app

# Copy package files first for better layer caching
COPY package*.json ./

# Install only production dependencies
RUN npm ci --only=production

# Stage 2: Production runner
FROM node:18-alpine AS runner
WORKDIR /app

# Create non-privileged user
RUN addgroup -g 1001 -S nodejs && \
    adduser -S appuser -u 1001 -G nodejs

# Copy dependencies from deps stage
COPY --from=deps /app/node_modules ./node_modules

# Copy application source
COPY server.js ./
COPY package.json ./

# Set ownership to non-privileged user
RUN chown -R appuser:nodejs /app

# Switch to non-privileged user
USER appuser

# Expose application port
EXPOSE 3001

# Start the application
CMD ["node", "server.js"]
