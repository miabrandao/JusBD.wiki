# Procedure para popular a tabela RedeSocial:

DELIMITER $$

CREATE PROCEDURE sp_insereRede(IN idLotacao INT)
BEGIN

	INSERT INTO redesocial
	(	magistrado_id1,
		cargo_id1,
		lotacao_origem_id1,
		magistrado_id2,
		cargo_id2,
		lotacao_origem_id2
	)
	SELECT 
		c1.id as magistrado_id1,
		c1.cargo_origem_id as cargo_origem_id1,
		c1.lotacao_origem_id as lotacao_origem_id1,
		c2.id as magistrado_id2,
		c2.cargo_origem_id as cargo_origem_id2,
		c2.lotacao_origem_id as lotacao_origem_id2
	FROM 
		dados_cadastrais c1
	INNER JOIN 
		dados_cadastrais c2 
		ON (c1.tribunal_referente_id=c2.tribunal_referente_id 
			and c1.id <> c2.id)
	WHERE 
    c1.lotacao_origem_id = c2.lotacao_origem_id
    and c1.Lotação_Origem <> 'Magistrado Inativo'
    and c2.Lotação_Origem <> 'Magistrado Inativo'
	and c1.lotacao_origem_id = idLotacao;

END $$
DELIMITER ;

# Procedure auxiliar para a inserção das linhas na tabela RedeSocial:
DELIMITER $$
 
CREATE PROCEDURE sp_insereRedeFor()
BEGIN
	DECLARE ids INT;
    
    set ids = 1;
    
	WHILE ids <= 15463 DO
		call sp_insereRede(ids);
        SET ids = ids + 1;
	END WHILE;
    
END $$
DELIMITER ;

# Consulta 1 - Relação de cargos e seus respectivos salarios base, rendimentos totais e rendimentos líquidos:

SELECT  
  distinct(cargo) as Cargo,  
  DSCsubsídio_dec as Salário_Base,  
  DSCtotal_Rendimentos_dec as Rendimentos_Totais,  
  Rendimento_Líquido_dec  
FROM  
  contracheque  
WHERE  
  cargo is not null and  
  cargo <> '' and DSCsubsídio > 0 and  
  DSCsubsídio_dec is not null and  
  DSCtotal_Rendimentos_dec is not null and  
  Rendimento_Líquido_dec is not null  
ORDER BY 4 ASC; 

# Consulta 2 -  PIB (Produto Interno Bruto) versus despesas com o PJ (Poder Judiciário) porregi ̃ao brasileira no período de 2004 até 2017.

SELECT  
  desc_uf as Regiao, pib as PIB, dpj as Despesas_PJ
FROM  
  estatisticas_poder_judiciario
WHERE  
  desc_uf IN ('Nordeste', 'Norte', 'Sudeste', 'Centro-Oeste', 'Sul')
  AND ano BETWEEN 2004 AND 2017
GROUP BY desc_uf
ORDER BY pib DESC;