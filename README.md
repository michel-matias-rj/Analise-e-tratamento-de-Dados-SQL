# Analise-e-tratamento-de-Dados-SQL
Analise e tratamento de dados no Postgre SQL tratando os dados e plotando métricas para insights estratégicos para visualizar em uma tabela interativa de Business Intelligence.
[Analise e tratamento de Dados.sql](https://github.com/user-attachments/files/26193507/Analise.e.tratamento.de.Dados.sql)

---- ABRINDO AS TABELAS PARA LEITURA DOS DADOS ----

SELECT table_name
FROM information_schema.tables
WHERE table_schema = 'public';


--- ABRINDO AS TABELAS PARA ANALISAR OS DADOS ---
SELECT *
FROM atendimentos a; -- Tabela atendimentos

SELECT *
FROM clientes c; -- Tabela clientes


-- Ao rodar a Query foi identificado a necessidade de tratar alguns dados para padronização das informações 
-- Usando o UPPER para deixar o nome das cidades em Maiúsculo
-- Usando o TRIM para tirar os espaços desnecessários

SELECT 
    UPPER(TRIM(c.cidade)) AS cidade_limpa,
    SUM(valor) AS receita_total
FROM atendimentos a
JOIN clientes c ON a.id_paciente = c.id_paciente
GROUP BY 1
ORDER BY 2 DESC;


---- Criar tabela temporária com dados tratados ----

-- Criar tabela temporária com dados tratados
CREATE TEMP TABLE atendimentos_tratados AS
SELECT 
    a.id_paciente,
    a.especialidade,
    CAST(a.valor AS NUMERIC) AS valor,
    CASE 
        WHEN UPPER(TRIM(c.cidade)) LIKE 'NOVA %GUACU%' 
             OR UPPER(TRIM(c.cidade)) = 'NI' THEN 'NOVA IGUAÇU'
        WHEN UPPER(TRIM(c.cidade)) LIKE 'RIO %JANEIRO%' 
             OR UPPER(TRIM(c.cidade)) IN ('RJ', 'RIO JANEIRO', 'RIO DE JANEIR') THEN 'RIO DE JANEIRO'
        WHEN UPPER(TRIM(c.cidade)) LIKE 'S%O JO%O%MERITI%' 
             OR UPPER(TRIM(c.cidade)) = 'SAO JOAO' THEN 'SÃO JOÃO DE MERITI'
        WHEN UPPER(TRIM(c.cidade)) = 'NILOPOLIS' THEN 'NILÓPOLIS'
        WHEN c.cidade IS NULL 
             OR TRIM(c.cidade) ~ '^[0,.\-]+$' 
             OR UPPER(TRIM(c.cidade)) IN ('XXX', 'CENTRO', '000000', '') THEN 'NÃO INFORMADO'
        ELSE UPPER(TRIM(c.cidade))
    END AS cidade,
    c.sexo,
    a.data_atendimento
FROM atendimentos a
JOIN clientes c ON a.id_paciente = c.id_paciente;


---- RECEITA POR CIDADE ----

SELECT cidade,
       SUM(valor) AS receita_total,
       COUNT(*) AS qtd_atendimentos
FROM atendimentos_tratados
GROUP BY cidade
ORDER BY receita_total DESC, qtd_atendimentos DESC; 

---- FATURAMENTO POR ESPECIALIDADE ----

SELECT especialidade,
       SUM(valor) AS faturamento_total
FROM atendimentos_tratados
GROUP BY especialidade
ORDER BY faturamento_total DESC;

---- TOP  PACIENTES ( MAIOR FATURADO + QTDE ATENDIMENTOS , CONSIDERANDO 'PSIQUIATRIA' 'CLINICA GERAL' 'ENDOCRINOLOGIA')

SELECT id_paciente,
       SUM(valor) AS total_faturado,
       COUNT(*) AS qtde_atendimentos
FROM atendimentos_tratados
WHERE UPPER(TRIM(especialidade)) IN ('PSIQUIATRIA', 'CLÍNICA GERAL', 'ENDOCRINOLOGIA') # esse cara aqui
GROUP BY id_paciente
ORDER BY total_faturado DESC, qtde_atendimentos DESC
LIMIT 10;


---- QTDE DE ATENDIMENTOS POR ESPECIALIDADE ----

SELECT especialidade,
       COUNT(*) AS qtd_atendimentos
FROM atendimentos_tratados
GROUP BY especialidade
ORDER BY qtd_atendimentos DESC;

---- FATURAMENTO CONSIDERANDO OS PACIENTES DA CIDADE DO RIO DE DE JANEIRO ----

SELECT 
    SUM(valor) AS faturamento_rio
FROM atendimentos_tratados
WHERE cidade = 'RIO DE JANEIRO'


 ---- PACIENTES ATENDIDOS UMA VEZ E RETORNARAM NO MÊS SEGUINTE----
WITH atendimentos_por_mes AS (
    SELECT 
        id_paciente,
        DATE_TRUNC('month', data_atendimento) AS mes,
        COUNT(*) AS qtd_atendimentos
    FROM atendimentos_tratados
    GROUP BY id_paciente, DATE_TRUNC('month', data_atendimento)
)
SELECT DISTINCT a1.id_paciente
FROM atendimentos_por_mes a1
JOIN atendimentos_por_mes a2
  ON a1.id_paciente = a2.id_paciente
 AND a2.mes = a1.mes + INTERVAL '1 month'
WHERE a1.qtd_atendimentos = 1
  AND a2.qtd_atendimentos >= 1
ORDER BY a1.id_paciente;

---- RODANDO O SELECT  NA TABELA TRATADA PARA SALVAR EM CSV PARA INTEGRAR NO POWER BI ----
