# Vídeo Café de Empreendedores

Composição HyperFrames vertical 9:16 (1080×1920) para o showcase do Grupo Nobre.

## Desenvolvimento

```powershell
pnpm install
pnpm dlx hyperframes preview
```

## Render

É necessário ter FFmpeg e FFprobe disponíveis no PATH:

```powershell
pnpm dlx hyperframes render --output renders/video-cafe-empreendedores.mp4 --fps 30 --quality standard
```

O vídeo é silencioso por design.
