namespace Infrastructure.Repositories.Persistence
{
    using Application.Contracts.Persistence;
    using Application.Features.Exactus.Command.GeneraCompraPto100;
    using Infrastructure.Persistence.Context;
    using Microsoft.Data.SqlClient;
    using Microsoft.EntityFrameworkCore;
    using System.Data;
    public class ExactusRepository: IExactusRepository
    {
        protected readonly ApplicationDbContext _context;
        public ExactusRepository(ApplicationDbContext context) 
        {
            _context=context;
        }

        public async Task<string> GenerarCompraPto100(GeneraCompraPto100Command request)
        {
            using var transaction = await _context.Database.BeginTransactionAsync();

            try
            {
                var rpta1=await EjecutarExactusCPIngresarDocumentoAsync(
                    request.psConjunto, request.psProveedor, request.psDocumento, request.psTipo, request.pnSubtipo,
                    request.pdtFechaDocumento, request.pdtFechaRige, request.pdtFechaVence, request.pdtFechaContable, request.psAplicacion,
                    request.psMoneda, request.psCondicionPago, request.pnSubtotal, request.pnDescuento, request.pnImpuesto1, request.pnImpuesto2,
                    request.pnRubro1, request.pnRubro2, request.psCodigoRetencion, request.psCuentaBancaria, request.psRubro1Doc, request.psRubro2Doc,
                    request.psRubro3Doc, request.psRubro4Doc, request.psRubro5Doc, request.psRubro6Doc, request.psRubro7Doc, request.psRubro8Doc,
                    request.psRubro9Doc, request.psRubro10Doc, request.psPlantillaDistribucion, request.psNotas, request.psDocAsociado, request.psTipoAsociado,
                    request.psUsuario, request.pbGeneraAsiento
                    );
                await EjecutarExactusCPAgregarCierreAsientoAsync(
                        request.psConjunto, request.psProveedor, request.psDocumento, request.psTipo, request.psAplicacion,
                        request.psCentroCosto, request.psCuentaContable, request.pnTotal);
                await EjecutarExactusCPFinalizarTransaccionAsync(
                        request.psConjunto, request.psProveedor, request.psDocumento, request.psTipo);
                await transaction.CommitAsync();
                return "Ejecucion exitosa, asiento creado Asiento:" + rpta1.asiento;
            }
            catch (Exception ex)
            {
                await transaction.RollbackAsync();

                throw new ApplicationException(ex.Message);
            }
        }

        private async Task<(string? asiento, string? mensajeError)> EjecutarExactusCPIngresarDocumentoAsync(
            string? psConjunto, string? psProveedor, string? psDocumento, string? psTipo, int? pnSubtipo, 
            DateTime? pdtFechaDocumento, DateTime? pdtFechaRige, DateTime? pdtFechaVence, DateTime? pdtFechaContable, string? psAplicacion,
            string? psMoneda, string? psCondicionPago, decimal? pnSubtotal, decimal? pnDescuento, decimal? pnImpuesto1, decimal? pnImpuesto2,
            decimal? pnRubro1, decimal? pnRubro2, string? psCodigoRetencion, string? psCuentaBancaria, string? psRubro1Doc, string? psRubro2Doc,
            string? psRubro3Doc, string? psRubro4Doc, string? psRubro5Doc, string? psRubro6Doc, string? psRubro7Doc, string? psRubro8Doc,
            string? psRubro9Doc, string? psRubro10Doc, string? psPlantillaDistribucion, string? psNotas, string? psDocAsociado, string? psTipoAsociado,
            string? psUsuario, bool? pbGeneraAsiento)
        {
            // Crear los parámetros de SQL
            var paramAsiento = new SqlParameter
            {
                ParameterName = "@psAsiento",
                SqlDbType = SqlDbType.VarChar,
                Direction = ParameterDirection.Output,
                Size = 10
            };

            var paramMensajeError = new SqlParameter
            {
                ParameterName = "@psMensajeError",
                SqlDbType = SqlDbType.VarChar,
                Direction = ParameterDirection.Output,
                Size = 250
            };

            SqlParameter[] sqlParams =
            {
                new SqlParameter("@psConjunto", psConjunto),
                new SqlParameter("@psProveedor", psProveedor),
                new SqlParameter("@psDocumento", psDocumento),
                new SqlParameter("@psTipo", psTipo),
                new SqlParameter("@pnSubtipo", pnSubtipo),
                new SqlParameter("@pdtFechaDocumento", pdtFechaDocumento),
                new SqlParameter("@pdtFechaRige", pdtFechaRige){ IsNullable = true, SqlValue = pdtFechaRige==null? DBNull.Value:pdtFechaRige },
                new SqlParameter("@pdtFechaVence", pdtFechaVence){ IsNullable = true, SqlValue = pdtFechaVence ==null? DBNull.Value:pdtFechaVence },
                new SqlParameter("@pdtFechaContable", pdtFechaContable){ IsNullable = true, SqlValue = pdtFechaContable ==null? DBNull.Value:pdtFechaContable },
                new SqlParameter("@psAplicacion", psAplicacion),
                new SqlParameter("@psMoneda", psMoneda),
                new SqlParameter("@psCondicionPago", psCondicionPago){ IsNullable = true, SqlValue = psCondicionPago ==null? DBNull.Value:psCondicionPago },
                new SqlParameter("@pnSubtotal", pnSubtotal),
                new SqlParameter("@pnDescuento", pnDescuento),
                new SqlParameter("@pnImpuesto1", pnImpuesto1),
                new SqlParameter("@pnImpuesto2", pnImpuesto2),
                new SqlParameter("@pnRubro1", pnRubro1),
                new SqlParameter("@pnRubro2", pnRubro2),
                new SqlParameter("@psCodigoRetencion", psCodigoRetencion){ IsNullable = true, SqlValue = psCodigoRetencion==null? DBNull.Value:psCodigoRetencion },
                new SqlParameter("@psCuentaBancaria", psCuentaBancaria){ IsNullable = true, SqlValue = psCuentaBancaria==null? DBNull.Value:psCuentaBancaria },
                new SqlParameter("@psRubro1Doc", psRubro1Doc){ IsNullable = true, SqlValue = psRubro1Doc==null? DBNull.Value:psRubro1Doc },
                new SqlParameter("@psRubro2Doc", psRubro2Doc){ IsNullable = true, SqlValue = psRubro2Doc ==null? DBNull.Value:psRubro2Doc },
                new SqlParameter("@psRubro3Doc", psRubro3Doc){ IsNullable = true, SqlValue = psRubro3Doc ==null? DBNull.Value:psRubro3Doc },                
                new SqlParameter("@psRubro4Doc", psRubro4Doc){ IsNullable = true, SqlValue = psRubro4Doc ==null? DBNull.Value:psRubro4Doc },
                new SqlParameter("@psRubro5Doc", psRubro5Doc){ IsNullable = true, SqlValue = psRubro5Doc ==null? DBNull.Value:psRubro5Doc },
                new SqlParameter("@psRubro6Doc", psRubro6Doc){ IsNullable = true, SqlValue = psRubro6Doc ==null? DBNull.Value:psRubro6Doc },
                new SqlParameter("@psRubro7Doc", psRubro7Doc){ IsNullable = true, SqlValue = psRubro7Doc ==null? DBNull.Value:psRubro7Doc },
                new SqlParameter("@psRubro8Doc", psRubro8Doc){ IsNullable = true, SqlValue = psRubro8Doc ==null? DBNull.Value:psRubro8Doc },
                new SqlParameter("@psRubro9Doc", psRubro9Doc){ IsNullable = true, SqlValue = psRubro9Doc ==null? DBNull.Value:psRubro9Doc },
                new SqlParameter("@psRubro10Doc", psRubro10Doc){ IsNullable = true, SqlValue = psRubro10Doc ==null? DBNull.Value:psRubro10Doc },
                new SqlParameter("@psDistribucion", psPlantillaDistribucion){ IsNullable = true, SqlValue = psPlantillaDistribucion ==null? DBNull.Value:psPlantillaDistribucion },
                new SqlParameter("@psNotas", psNotas),
                new SqlParameter("@psDocAsociado", psDocAsociado){ IsNullable = true, SqlValue = psPlantillaDistribucion ==null? "":psPlantillaDistribucion },
                new SqlParameter("@psTipoAsociado", psTipoAsociado){ IsNullable = true, SqlValue = psPlantillaDistribucion ==null? "":psPlantillaDistribucion },
                new SqlParameter("@psUsuario", psUsuario){ IsNullable = true, SqlValue =psUsuario ==null? "SA":psUsuario },
                new SqlParameter("@pbGeneraAsiento", pbGeneraAsiento),
                paramAsiento,
                paramMensajeError
            };

            // Ejecuta el procedimiento almacenado
            await _context.Database.ExecuteSqlRawAsync("EXEC [EAFCMAQ].[Exactus_CP_Ingresar_Documento] @psConjunto,@psProveedor,@psDocumento,@psTipo,@pnSubtipo,@pdtFechaDocumento,@pdtFechaRige,@pdtFechaVence,@pdtFechaContable,@psAplicacion,@psMoneda,@psCondicionPago,@pnSubtotal,@pnDescuento,@pnImpuesto1,@pnImpuesto2,@pnRubro1,@pnRubro2,@psCodigoRetencion,@psCuentaBancaria,@psRubro1Doc,@psRubro2Doc,@psRubro3Doc,@psRubro4Doc,@psRubro5Doc,@psRubro6Doc,@psRubro7Doc,@psRubro8Doc,@psRubro9Doc,@psRubro10Doc,@psDistribucion,@psNotas,@psDocAsociado,@psTipoAsociado,@psUsuario,@pbGeneraAsiento,@psAsiento Output,@psMensajeError Output", sqlParams);

            // Obtiene los valores de los parámetros de salida
            var valueOutputAsiento = paramAsiento.Value?.ToString();
            var sMensajeError = paramMensajeError.Value?.ToString();

            if (!string.IsNullOrEmpty(sMensajeError) && !string.IsNullOrEmpty(valueOutputAsiento))
            {
                throw new ApplicationException($"Error en el Procedure 'Exactus_CP_Ingresar_Documento' con el siguiente mensaje error: '{sMensajeError}'.");
                // Trata el error
            }
            return (valueOutputAsiento, sMensajeError);

        }

        private async Task<string?> EjecutarExactusCPAgregarCierreAsientoAsync(
            string? psConjunto, string? psProveedor, string? psDocumento, string? psTipo,  string? psAplicacion, 
            string? psCentroCosto, string? psCuentaContable, decimal? pnTotal )
        {
            
            var paramMensajeError = new SqlParameter
            {
                ParameterName = "@psMensajeError",
                SqlDbType = SqlDbType.VarChar,
                Direction = ParameterDirection.Output,
                Size = 250
            };

            SqlParameter[] sqlParams =
            {
                new SqlParameter("@psConjunto", psConjunto),
                new SqlParameter("@psProveedor", psProveedor),
                new SqlParameter("@psDocumento", psDocumento),
                new SqlParameter("@psTipo", psTipo),
                new SqlParameter("@psCentroCosto", psCentroCosto),
                new SqlParameter("@psCuentaContable", psCuentaContable),
                new SqlParameter("@psReferencia",psAplicacion ),
                new SqlParameter("@psNIT",psProveedor ),
                new SqlParameter("@pnMonto", pnTotal),
                paramMensajeError
            };

            // Ejecuta el procedimiento almacenado
            await _context.Database.ExecuteSqlRawAsync("EXEC [EAFCMAQ].[Exactus_CP_Agregar_Cierre_Asiento] @psConjunto,@psProveedor,@psDocumento,@psTipo,@psCentroCosto,@psCuentaContable,@psReferencia,@psNIT,@pnMonto,@psMensajeError Output", sqlParams);

            // Obtiene los valores de los parámetros de salida
            var sMensajeError = paramMensajeError.Value?.ToString();

            if (!string.IsNullOrEmpty(sMensajeError))
            {
                throw new ApplicationException($"Error en el Procedure 'Exactus_CP_Agregar_Cierre_Asiento' con el siguiente mensaje error: '{sMensajeError}'.");
            }
            return sMensajeError;

        }

        private async Task<string?> EjecutarExactusCPFinalizarTransaccionAsync(
                string? psConjunto, string? psProveedor, string? psDocumento, string? psTipo)
        {

            var paramMensajeError = new SqlParameter
            {
                ParameterName = "@psMensajeError",
                SqlDbType = SqlDbType.VarChar,
                Direction = ParameterDirection.Output,
                Size = 250
            };

            SqlParameter[] sqlParams =
            {                
                new SqlParameter("@psConjunto", psConjunto),
                new SqlParameter("@psProveedor", psProveedor),
                new SqlParameter("@psDocumento", psDocumento),
                new SqlParameter("@psTipo", psTipo),
                paramMensajeError
            };

            // Ejecuta el procedimiento almacenado
            await _context.Database.ExecuteSqlRawAsync("EXEC [EAFCMAQ].[Exactus_CP_Finalizar_Transaccion] @psConjunto,@psProveedor,@psDocumento,@psTipo,@psMensajeError Output", sqlParams);

            // Obtiene los valores de los parámetros de salida
            var sMensajeError = paramMensajeError.Value?.ToString();

            if (!string.IsNullOrEmpty(sMensajeError))
            {
                throw new ApplicationException($"Error en el Procedure 'Exactus_CP_Finalizar_Transaccion' con el siguiente mensaje error: '{sMensajeError}'.");
            }
            return sMensajeError;

        }


    }
}
