# Final-project-beta-Programmable-Matter-Project


star: {
    points: 150,
    getPosition: (index, total, centerX, centerY, size) => {
        // FIXED STAR GEOMETRY
        const starPoints = 5; // 5-point star
        const outerRadius = size;
        const innerRadius = size * 0.4; // Better proportion
        
        // Calculate which star segment we're in (0-9 for 5 points * 2)
        const starIndex = index % (starPoints * 2);
        const isOuter = starIndex % 2 === 0;
        const pointIndex = Math.floor(starIndex / 2);
        
        // Calculate angle for this point
        const baseAngle = (pointIndex * 2 * Math.PI) / starPoints;
        const angle = isOuter ? baseAngle : baseAngle + Math.PI / starPoints;
        const radius = isOuter ? outerRadius : innerRadius;
        
        // Rotate so star points upward
        const rotatedAngle = angle - Math.PI / 2;
        
        return {
            x: centerX + Math.cos(rotatedAngle) * radius,
            y: centerY + Math.sin(rotatedAngle) * radius
        };
    },
    drawOutline: (ctx, centerX, centerY, size) => {
        const starPoints = 5;
        const outerRadius = size;
        const innerRadius = size * 0.4;
        
        ctx.beginPath();
        
        // Draw star outline
        for (let i = 0; i <= starPoints * 2; i++) {
            const isOuter = i % 2 === 0;
            const pointIndex = Math.floor(i / 2);
            const baseAngle = (pointIndex * 2 * Math.PI) / starPoints;
            const angle = isOuter ? baseAngle : baseAngle + Math.PI / starPoints;
            const radius = isOuter ? outerRadius : innerRadius;
            
            const rotatedAngle = angle - Math.PI / 2;
            const x = centerX + Math.cos(rotatedAngle) * radius;
            const y = centerY + Math.sin(rotatedAngle) * radius;
            
            if (i === 0) {
                ctx.moveTo(x, y);
            } else {
                ctx.lineTo(x, y);
            }
        }
        
        ctx.closePath();
        ctx.stroke();
    }
},
