 public async Task<List<DocumentoCompra>> ObtenerDocumentosCompraPorPeriodo(string? periodo)
        {
            try
            {
                using (var command = _context.Database.GetDbConnection().CreateCommand())
                {
                    command.CommandText = "SP_EXACTUS_GeneraCompraPto100";
                    command.CommandType = CommandType.StoredProcedure;
                    command.Parameters.Add(new SqlParameter("@Periodo", periodo));

                    _context.Database.OpenConnection();

                    using (var result = await command.ExecuteReaderAsync())
                    {
                        var documentosCompra = new List<DocumentoCompra>();

                        while (result.Read())
                        {
                            documentosCompra.Add(new DocumentoCompra
                            {
                                RucProveedor = result["Ruc"].ToString(),
                                NroDocumento = result["NroDocumento"].ToString()
                            });
                        }

                        return documentosCompra;
                    }
                }
            }
            catch (Exception e)
            {

                throw new ApplicationException(e.Message);
            }
            finally
            {
                if (_context.Database.GetDbConnection().State == ConnectionState.Open)
                {
                    _context.Database.CloseConnection();
                }
            }
        }

        public async Task<GeneraCompraPto100Dto> ObtengoDatosDelDocumento(string? periodo, string? RUC, string? nFacNumeroProvee)
        {
            try
            {
                using (var command = _context.Database.GetDbConnection().CreateCommand())
                {
                    command.CommandText = "SP_EXACTUS_CompraPto100";
                    command.CommandType = CommandType.StoredProcedure;
                    command.Parameters.Add(new SqlParameter("@Periodo", periodo));
                    command.Parameters.Add(new SqlParameter("@RUC", RUC));
                    command.Parameters.Add(new SqlParameter("@cFacNumeroProvee", nFacNumeroProvee));

                    _context.Database.OpenConnection();

                    using (var result = await command.ExecuteReaderAsync())
                    {
                        var compraDto = new GeneraCompraPto100Dto();

                        if (result.Read())
                        {
                            compraDto.PsConjunto = result["psConjunto"] != DBNull.Value ? result["psConjunto"].ToString() : null;
                            compraDto.PsProveedor = result["psProveedor"] != DBNull.Value ? result["psProveedor"].ToString() : null;
                            compraDto.PsDocumento = result["psDocumento"] != DBNull.Value ? result["psDocumento"].ToString() : null;
                            compraDto.PsTipo = result["psTipo"] != DBNull.Value ? result["psTipo"].ToString() : null;

                            if (result["pnSubtipo"] != DBNull.Value && Int32.TryParse(result["pnSubtipo"].ToString(), out var pnSubtipo))
                            {
                                compraDto.PnSubtipo = pnSubtipo;
                            }
                            if (result["pdtFechaDocumento"] != DBNull.Value && DateTime.TryParse(result["pdtFechaDocumento"].ToString(), out var pdtFechaDocumento))
                            {
                                compraDto.PdtFechaDocumento = pdtFechaDocumento;
                            }
                            if (result["pdtFechaRige"] != DBNull.Value && DateTime.TryParse(result["pdtFechaRige"].ToString(), out var pdtFechaRige))
                            {
                                compraDto.PdtFechaRige = pdtFechaRige;
                            }
                            if (result["pdtFechaVence"] != DBNull.Value && DateTime.TryParse(result["pdtFechaVence"].ToString(), out var pdtFechaVence))
                            {
                                compraDto.PdtFechaVence = pdtFechaVence;
                            }
                            if (result["pdtFechaContable"] != DBNull.Value && DateTime.TryParse(result["pdtFechaContable"].ToString(), out var pdtFechaContable))
                            {
                                compraDto.PdtFechaContable = pdtFechaContable;
                            }
                            compraDto.PsAplicacion = result["psAplicacion"] != DBNull.Value ? result["psAplicacion"].ToString() : null;
                            compraDto.PsMoneda = result["psMoneda"] != DBNull.Value ? result["psMoneda"].ToString() : null;
                            compraDto.PsCondicionPago = result["psCondicionPago"] != DBNull.Value ? result["psCondicionPago"].ToString() : null;

                            if (result["pnSubtotal"] != DBNull.Value && Decimal.TryParse(result["pnSubtotal"].ToString(), out var pnSubtotal))
                            {
                                compraDto.PnSubtotal = pnSubtotal;
                            }
                            if (result["pnDescuento"] != DBNull.Value && Decimal.TryParse(result["pnDescuento"].ToString(), out var pnDescuento))
                            {
                                compraDto.PnDescuento = pnDescuento;
                            }
                            if (result["pnImpuesto1"] != DBNull.Value && Decimal.TryParse(result["pnImpuesto1"].ToString(), out var pnImpuesto1))
                            {
                                compraDto.PnImpuesto1 = pnImpuesto1;
                            }
                            if (result["pnImpuesto2"] != DBNull.Value && Decimal.TryParse(result["pnImpuesto2"].ToString(), out var pnImpuesto2))
                            {
                                compraDto.PnImpuesto2 = pnImpuesto2;
                            }
                            if (result["pnRubro1"] != DBNull.Value && Decimal.TryParse(result["pnRubro1"].ToString(), out var pnRubro1))
                            {
                                compraDto.PnRubro1 = pnRubro1;
                            }
                            if (result["pnRubro2"] != DBNull.Value && Decimal.TryParse(result["pnRubro2"].ToString(), out var pnRubro2))
                            {
                                compraDto.PnRubro2 = pnRubro2;
                            }
                            compraDto.PsCodigoRetencion = result["psCodigoRetencion"] != DBNull.Value ? result["psCodigoRetencion"].ToString() : null;
                            compraDto.PsCuentaBancaria = result["psCuentaBancaria"] != DBNull.Value ? result["psCuentaBancaria"].ToString() : null;
                            compraDto.PsRubro1Doc = result["psRubro1Doc"] != DBNull.Value ? result["psRubro1Doc"].ToString() : null;
                            compraDto.PsRubro2Doc = result["psRubro2Doc"] != DBNull.Value ? result["psRubro2Doc"].ToString() : null;
                            compraDto.PsRubro3Doc = result["psRubro3Doc"] != DBNull.Value ? result["psRubro3Doc"].ToString() : null;
                            compraDto.PsRubro4Doc = result["psRubro4Doc"] != DBNull.Value ? result["psRubro4Doc"].ToString() : null;
                            compraDto.PsRubro5Doc = result["psRubro5Doc"] != DBNull.Value ? result["psRubro5Doc"].ToString() : null;
                            compraDto.PsRubro6Doc = result["psRubro6Doc"] != DBNull.Value ? result["psRubro6Doc"].ToString() : null;
                            compraDto.PsRubro7Doc = result["psRubro7Doc"] != DBNull.Value ? result["psRubro7Doc"].ToString() : null;
                            compraDto.PsRubro8Doc = result["psRubro8Doc"] != DBNull.Value ? result["psRubro8Doc"].ToString() : null;
                            compraDto.PsRubro9Doc = result["psRubro9Doc"] != DBNull.Value ? result["psRubro9Doc"].ToString() : null;
                            compraDto.PsRubro10Doc = result["psRubro10Doc"] != DBNull.Value ? result["psRubro10Doc"].ToString() : null;
                            compraDto.PsPlantillaDistribucion = result["psPlantillaDistribucion"] != DBNull.Value ? result["psPlantillaDistribucion"].ToString() : null;
                            compraDto.PsNotas = result["psNotas"] != DBNull.Value ? result["psNotas"].ToString() : null;
                            compraDto.PsDocAsociado = result["psDocAsociado"] != DBNull.Value ? result["psDocAsociado"].ToString() : null;
                            compraDto.PsTipoAsociado = result["psTipoAsociado"] != DBNull.Value ? result["psTipoAsociado"].ToString() : null;
                            compraDto.PsUsuario = result["psUsuario"] != DBNull.Value ? result["psUsuario"].ToString() : null;
                            if (result["pbGeneraAsiento"] != DBNull.Value && Boolean.TryParse(result["pbGeneraAsiento"].ToString(), out var pbGeneraAsiento))
                            {
                                compraDto.PbGeneraAsiento = pbGeneraAsiento;
                            }
                            compraDto.PsCentroCosto = result["psCentroCosto"] != DBNull.Value ? result["psCentroCosto"].ToString() : null;
                            compraDto.PsCuentaContable = result["psCuentaContable"] != DBNull.Value ? result["psCuentaContable"].ToString() : null;
                            if (result["pnTotal"] != DBNull.Value && Decimal.TryParse(result["pnTotal"].ToString(), out var pnTotal))
                            {
                                compraDto.PnTotal = pnTotal;
                            }
                        }

                        return compraDto;
                    }
                }
            }
            catch (Exception e)
            {
                throw new ApplicationException(e.Message);
            }
            finally
            {
                if (_context.Database.GetDbConnection().State == ConnectionState.Open)
                {
                    _context.Database.CloseConnection();
                }
            }
        }
