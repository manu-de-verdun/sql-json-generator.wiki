	var searchOptions = {
		id_chamado: req.body.id_chamado
	}

	var updateOptions = {
		id_categoria_chamado_estado: req.body.id_categoria_chamado_estado
	}

        chamadoDAO.update(searchOptions, updateOptions, function (err, result) { callback(err, result);

Update a table (through table DAO update function)


	this.update = function (searchOptions, updateOptions, callback) {

        var queryParams = {
            $update: 'chamados',
            $set: updateOptions,
            $where: []
        };

        if (searchOptions.id_chamado) {
            queryParams.$where.push(
                { id_chamado: searchOptions.id_chamado }
            );
        }
        
        var generatedQuery = sqlGenerator.update(queryParams);
        if (!generatedQuery) return callback({
            status: 500,
            sqlJsonGenerator: "Error while generating SQL"
        }, null);

        db.query(generatedQuery, function (err, results) {
            if (err) {
                err.sql = generatedQuery;
                return callback(err, null);
            }

            callback(null, results);
        });
    };

will generate the following SQL:

> ``UPDATE `chamados` SET `id_categoria_chamado_estado` = '2' WHERE `id_chamado` = '35894'``