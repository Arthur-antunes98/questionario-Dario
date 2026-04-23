# questionario-Dario

# 1. Quantos usuários estão cadastrados no sistema?
Resposta: SELECT COUNT(*) FROM usuarios; <br>
  
  count 5
  
# 2. Qual o peso médio dos usuários?
Resposta: SELECT AVG(peso) FROM usuarios; <br>
  
  avg 73.0000000000000000

# 3. Qual usuário possui a maior meta diária?
Resposta: SELECT nome, meta_diaria_ml <br>
            FROM usuarios <br>
            ORDER BY meta_diaria_ml <br> 
            DESC LIMIT 1; <br>
            
  Carlos Lima: 3150

# 4. Qual usuário possui a menor meta diária?
Resposta: SELECT nome, meta_diaria_ml <br>
            FROM usuarios <br>
            ORDER BY meta_diaria_ml ASC <br>
            LIMIT 1; <br>
            
  Ana Paula: 2000

# 5. Qual o total de água ingerido por cada usuário?
Resposta: SELECT u.nome, SUM(i.quantidade_ml) AS total_agua <br>
          FROM usuarios u <br>
          JOIN ingestao_agua i ON u.id = i.usuario_id <br>
          GROUP BY u.nome; <br>
          
Carlos Lima: 12300 <br>
João Silva: 12300 <br>
Ana Paula: 12300 <br>
Pedro Santos: 12300 <br>
Maria Souza: 12300 <br>

# 6. Qual o total de água ingerido em um dia específico?
Resposta: SELECT SUM(quantidade_ml) AS total_agua <br>
          FROM ingestao_agua <br>
          WHERE DATE(data_hora) = '2026-04-19'; <br>

total_agua: 10250

# 7. Qual o usuário que mais bebeu água no período?
Resposta: SELECT u.nome, SUM(i.quantidade_ml) AS total_agua <br>
          FROM usuarios u <br>
          JOIN ingestao_agua i ON u.id = i.usuario_id <br>
          WHERE DATE(i.data_hora) = '2026-04-19' <br>
          GROUP BY u.nome <br>
          ORDER BY total_agua DESC <br>
          LIMIT 1; <br>

Ana Paula: 2050

# 8. Qual o usuário que menos bebeu água no período?
Resposta: SELECT u.nome, SUM(i.quantidade_ml) AS total_agua <br>
          FROM usuarios u <br>
          JOIN ingestao_agua i ON u.id = i.usuario_id <br>
          WHERE DATE(i.data_hora) = '2026-04-19' <br>
          GROUP BY u.nome <br>
          ORDER BY total_agua ASC <br>
          LIMIT 1; <br>

Ana Paula: 2050

# 9. Qual o consumo médio diário por usuário?
Resposta: SELECT u.nome, AVG(consumo_diario) AS media_diaria <br>
FROM ( <br>
   &nbsp; SELECT usuario_id, DATE(data_hora) AS dia, SUM(quantidade_ml) AS consumo_diario <br>
   &nbsp; FROM ingestao_agua <br>
   &nbsp; GROUP BY usuario_id, DATE(data_hora) <br>
) sub <br>
JOIN usuarios u ON u.id = sub.usuario_id <br>
GROUP BY u.nome; <br>

Pedro Santos: 2050.0000000000000000 <br>
Maria Souza: 2050.0000000000000000 <br>
Carlos Lima: 2050.0000000000000000 <br>
João Silva: 2050.0000000000000000 <br>
Ana Paula: 2050.0000000000000000 <br>

# 10. Qual o consumo médio por ingestão (copo)?
Resposta: SELECT AVG(quantidade_ml) AS media_por_copo <br>
FROM ingestao_agua; <br>

media_por_copo: 292.8571428571428571

# 11. Quanto cada usuário bebeu por dia?
Resposta: SELECT u.nome, DATE(i.data_hora) AS dia, SUM(i.quantidade_ml) AS total_agua <br>
FROM usuarios u <br>
JOIN ingestao_agua i ON u.id = i.usuario_id <br>
GROUP BY u.nome, DATE(i.data_hora) <br>
ORDER BY u.nome, dia; <br>

Ana Paula: Mesma quantidade todos os dias: 2050 <br>
Carlos Lima: Mesma quantidade todos os dias: 2050 <br>
João Silva: Mesma quantidade todos os dias: 2050 <br>
Maria Souza: Mesma quantidade todos os dias: 2050 <br>
Pedro Santos: Mesma quantidade todos os dias: 2050 <br>

# 12. Qual foi o dia com maior consumo total de água?
Resposta: SELECT DATE(data_hora) AS dia, SUM(quantidade_ml) AS total_agua <br>
FROM ingestao_agua <br>
GROUP BY DATE(data_hora) <br>
ORDER BY total_agua DESC <br>
LIMIT 1; <br>

dia: 2026-04-18 total_agua: 10250

# 13. Qual foi o dia com menor consumo total?
Resposta: SELECT DATE(data_hora) AS dia, SUM(quantidade_ml) AS total_agua <br>
FROM ingestao_agua <br>
GROUP BY DATE(data_hora) <br>
ORDER BY total_agua ASC <br>
LIMIT 1; <br>

dia: 2026-04-18 total_agua: 10250

# 14. Quantos registros de ingestão existem por dia?
Resposta: SELECT DATE(data_hora) AS dia, COUNT(*) AS total_registros <br>
FROM ingestao_agua <br>
GROUP BY DATE(data_hora) <br>
ORDER BY dia; <br>

Apenas um registro em cada dia.

# 15. Qual usuário atingiu a meta diária em cada dia?
Resposta: SELECT <br>
    u.nome, <br>
    DATE(i.data_hora) AS dia, <br>
    SUM(i.quantidade_ml) AS total_consumido, <br>
    m.meta_ml, <br>
    CASE <br>
        WHEN SUM(i.quantidade_ml) >= m.meta_ml THEN 'Sim' <br>
        ELSE 'Não' <br>
    END AS atingiu_meta <br>
FROM usuarios u <br>
JOIN ingestao_agua i ON u.id = i.usuario_id <br>
JOIN metas_diarias m ON u.id = m.usuario_id <br>
GROUP BY u.nome, DATE(i.data_hora), m.meta_ml <br>
ORDER BY u.nome, dia; <br>

Todos os usuários atingiram a meta diária.

# 16. Quantos dias cada usuário bateu a meta?
Resposta: SELECT nome, COUNT(*) AS dias_atingiu_meta <br>
FROM ( <br>
    SELECT <br>
        u.id, <br>
        u.nome, <br>
        DATE(i.data_hora) AS dia, <br>
        SUM(i.quantidade_ml) AS total_consumido, <br>
        m.meta_ml <br>
    FROM usuarios u <br>
    JOIN ingestao_agua i ON u.id = i.usuario_id <br>
    JOIN metas_diarias m ON u.id = m.usuario_id <br>
    GROUP BY u.id, u.nome, DATE(i.data_hora), m.meta_ml <br>
) sub <br>
WHERE total_consumido >= meta_ml <br>
GROUP BY nome; <br>

Cada usuário atingiu a meta duarnate 6 dias

# 17. Qual a porcentagem da meta atingida por dia por usuário?
Resposta: SELECT <br>
    u.nome, <br>
    DATE(i.data_hora) AS dia, <br>
    SUM(i.quantidade_ml) AS total_consumido, <br>
    m.meta_ml, <br>
    ROUND((SUM(i.quantidade_ml) * 100.0) / m.meta_ml, 2) AS porcentagem_meta <br>
FROM usuarios u <br>
JOIN ingestao_agua i ON u.id = i.usuario_id <br>
JOIN metas_diarias m ON u.id = m.usuario_id <br>
GROUP BY u.nome, DATE(i.data_hora), m.meta_ml <br>
ORDER BY u.nome, dia; <br>

Ana Paula: meta: 2000 porcentagem: 615.00
Carlos Lima: meta:3150 porcentagem: 390.48
João Silva: meta:2800 porcentagem: 439.29
Maria Souza: meta:2300 porcentagem: 534.78
Pedro Santos: meta:2600 porcentagem: 473.08

# 18. Qual usuário tem melhor desempenho (mais dias com meta atingida)?
Resposta: SELECT nome, COUNT(*) AS dias_atingiu_meta <br>
FROM ( <br>
    SELECT <br> 
        u.nome, <br>
        DATE(i.data_hora) AS dia, <br>
        SUM(i.quantidade_ml) AS total_consumido, <br>
        m.meta_ml <br>
    FROM usuarios u <br>
    JOIN ingestao_agua i ON u.id = i.usuario_id <br>
    JOIN metas_diarias m ON u.id = m.usuario_id <br>
    GROUP BY u.nome, DATE(i.data_hora), m.meta_ml <br>
) sub <br>
WHERE total_consumido >= meta_ml <br>
GROUP BY nome <br>
ORDER BY dias_atingiu_meta DESC <br>
LIMIT 1; <br>

João Sila: dias_atingiu_meta: 6

# 19. Em quais horários ocorre maior consumo de água?
Resposta: SELECT <br>
    EXTRACT(HOUR FROM data_hora) AS hora, <br>
    SUM(quantidade_ml) AS total_agua <br>
FROM ingestao_agua <br>
GROUP BY hora <br>
ORDER BY total_agua DESC <br>
LIMIT 1; <br>

hora: 16 total_agua: 12000

# 20. Qual o intervalo médio entre ingestões por usuário?
Resposta: SELECT <br>
    usuario_id, <br>
    AVG(EXTRACT(EPOCH FROM (data_hora - anterior))) / 60 AS intervalo_medio_minutos <br>
FROM ( <br>
    SELECT <br>
        usuario_id, <br>
        data_hora, <br>
        LAG(data_hora) OVER ( <br>
            PARTITION BY usuario_id <br>
            ORDER BY data_hora <br>
        ) AS anterior <br>
    FROM ingestao_agua <br>
) sub <br>
WHERE anterior IS NOT NULL <br>
GROUP BY usuario_id; <br>

Cada usuário tem um intervalo médio por minuto de 193.1707317073170667
